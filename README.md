# Witify workflows

Reusable GitHub Actions workflows shared by Witify's projects. A project calls one with a few lines; the logic lives here, in one place.

## Release PR

Opens the release pull request from the integration branch (`dev`) into the default branch (`main` or `master`), and refreshes its body on every push. The body holds:

- the **proposed version**: the model chooses `minor` or `major` from the same changes;
- a **changelog** an OpenAI model writes from the pull requests merged since the last release (titles, descriptions, labels) and the commit subjects;
- **deployment notes** read from the diff: added migrations, `.env.example` keys, changed `composer.json` and `package.json`.

It asks nothing of the project: no dependency, no commit convention, no file to keep up to date. Nothing is written to the repository, so there is no version commit to merge back into `dev`.

### Setup

Add `.github/workflows/release-pr.yml` to the project:

```yaml
name: Release PR

on:
  push:
    branches: [dev]
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write

jobs:
  release-pr:
    uses: witify/workflows/.github/workflows/release-pr.yml@v1
    secrets:
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      RELEASE_APP_PRIVATE_KEY: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

The repository needs three things:

- the secret `OPENAI_API_KEY`: an organization secret shared with it (organization settings, Secrets and variables, Actions), or a repository secret;
- the release GitHub App installed on it, and its private key in the secret `RELEASE_APP_PRIVATE_KEY` (see [GitHub App](#github-app));
- "Allow GitHub Actions to create and approve pull requests" turned on (repository settings, Actions, General), for the day the app is not available and `GITHUB_TOKEN` opens the pull request.

**Strongly recommended: set the custom property `release_flow` to `true` on the repository** (repository settings, Custom properties). Two organization rulesets target every repository where it is `true`, so a project has nothing else to create. From the command line, with a token that has the `admin:org` scope:

```sh
gh api --method PATCH orgs/witify/properties/values --input - <<'EOF'
{ "repository_names": ["<repo>"], "properties": [{ "property_name": "release_flow", "value": "true" }] }
EOF
```


- **Release : merge commit seulement**: pull requests into the default branch can only be merged with a merge commit; "Squash and merge" and "Rebase and merge" disappear from the merge button. The release pull request must be merged that way (see [What to know](#what-to-know)). Pull requests into `dev` keep every method. The rule also requires a pull request for every change to the default branch; organization and repository admins bypass it, so they can still push a hotfix straight to it.
- **dev : suppression interdite**: nobody can delete `dev`, admins included. The release pull request has `dev` as its head branch, so "Automatically delete head branches", or one click on "Delete branch" after the merge, would otherwise delete the integration branch. Pushes and force-pushes to `dev` are unchanged.

Both live in the organization settings, Repository, Rulesets, and appear in each repository's settings, Rules, Rulesets. The repository's default branch must be the branch that receives releases (`main` or `master`), not `dev`: the first ruleset targets the default branch.

### GitHub App

GitHub holds the workflows of a pull request that `GITHUB_TOKEN` opened for an approval: the runs are created without a job, then closed as failed when the pull request merges. The checks of the project would then skip the first push of every release: they only run from the next push to `dev`. So a GitHub App opens the release pull request, and the checks run on it from the start (see [Checks](#checks)).

One app serves every organization: [Witify Release](https://github.com/apps/witify-release), created once in the `witify` organization with:

- **Repository permissions**: Contents, read and write; Pull requests, read and write. This workflow asks for a token limited to the calling repository, with Contents read and Pull requests write. The write access to contents is for the projects that push their release branch themselves.
- **Webhook**: not active.
- **Where can this GitHub App be installed**: any account, so that the other organizations can install it. Installing it gives nothing to anyone without the private key.

Then, for each organization that holds projects:

1. Install the app on the organization, for all its repositories: https://github.com/apps/witify-release/installations/new.
2. Store the private key of the app (the `.pem` file) in the secret `RELEASE_APP_PRIVATE_KEY`:
   - as an organization secret, when the plan of the organization shares secrets with private repositories:

     ```sh
     gh secret set RELEASE_APP_PRIVATE_KEY --org <org> --visibility all < release-app.pem
     ```

   - as a repository secret otherwise (a free organization shares its secrets with public repositories only):

     ```sh
     gh secret set RELEASE_APP_PRIVATE_KEY --repo <org>/<repo> < release-app.pem
     ```

The Client ID of the app is not a secret: it is the default of the `app-client-id` input, so a project passes the private key and nothing else.

Without the secret, when the app is not installed on the repository, or when GitHub refuses the token, `GITHUB_TOKEN` opens the pull request and the run shows a warning. To check the setup of a project, run its Release PR workflow with `dry_run: true`: the summary says which of the two would open the pull request.

### Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `head` | `dev` | Branch that holds the work to release. Must match the `branches` of the `push` trigger. |
| `base` | the default branch | Branch that receives the release. |
| `title` | `Release` | Start of the pull request title. The proposed version follows it (`Release 1.4.0`) and is kept up to date on every refresh. |
| `language` | `fr` | Language of the changelog: `fr` or `en`. |
| `model` | `gpt-6-luna` | OpenAI model that writes the changelog and chooses the bump. |
| `app-client-id` | Witify's release app | Client ID of the [GitHub App](#github-app) that opens the pull request. Used only with the `RELEASE_APP_PRIVATE_KEY` secret. |
| `sentry-org` | none | Slug of the Sentry organisation (`witify`, `witify-qd`), exposed to the build as `SENTRY_ORG`. |
| `sentry-project` | none | Slug of the Sentry project, exposed to the build as `SENTRY_PROJECT`. |
| `dry_run` | `false` | Write the body to the run summary and create or change nothing. |

### What to know

- **Manual notes are kept.** The generated block sits between `<!-- release-pr:start -->` and `<!-- release-pr:end -->`. Text written outside the markers survives every refresh.
- **It never blocks a release.** Without `OPENAI_API_KEY`, or when the API fails, the pull request lists the merged pull requests as they are, the version is `minor` and the run shows a warning. Without the GitHub App token, `GITHUB_TOKEN` opens the pull request and the run shows a warning.
- **Merge the release pull request with a merge commit.** A squash or a rebase puts new commits on the default branch, so the commits of `dev` are never part of its history: they stay ahead, come back in the next changelog and deployment notes, and the two branches can conflict later. The release itself is still created. Merging the default branch back into `dev` does not fix it; only resetting `dev` to the default branch does. The `release_flow` property of the [setup](#setup) prevents the mistake.
- **The release pull request is the last check before production.** The check workflows of the project run on it at every push to `dev` (see [Checks](#checks)). Merge it when they are green.
- **Try it first** on a project with `dry_run: true`.

## Release

Creates the GitHub release, and its tag, when the release pull request is merged into the default branch. The notes are the changelog and the deployment notes of the pull request.

### Setup

Add `.github/workflows/release.yml` to the project, next to `release-pr.yml`. Both files must be on `dev` and on the default branch.

```yaml
name: Release

on:
  pull_request:
    types: [closed]

permissions:
  contents: write

jobs:
  release:
    uses: witify/workflows/.github/workflows/release.yml@v1
```

### Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `head` | `dev` | Branch that holds the work to release. Same value as in `release-pr.yml`. |
| `base` | the default branch | Branch that receives the release. |
| `dry_run` | `false` | Write the release to the run summary and create nothing. |

### What to know

- **The version** is the latest `vX.Y.Z` tag of the repository, raised by the bump of the pull request: `minor` or `major`, never `patch`. Without a readable bump it is `minor`.
- **A repository without any version tag starts at `v1.0.0`.** To start elsewhere, push the tag of the version already in production before the first release.
- **Only the release pull request makes a release.** A hotfix merged straight into the default branch makes none; its changes are part of the next one.
- **A second run on the same merge makes no second release.**

## Deploy branch

Builds the frontend assets in CI and force-pushes the source and the build to a deploy branch: the production branch to `deploy`, `dev` to `deploy-dev`. The server (Forge) deploys the deploy branch and never runs npm.

### Setup

Add `.github/workflows/build-deploy-branch.yml` to the project, on `dev` and on the production branch:

```yaml
name: Build deploy branch

on:
  push:
    branches: [dev, main]

permissions:
  contents: write

jobs:
  build:
    uses: witify/workflows/.github/workflows/deploy-branch.yml@v1
```

- Use `master` instead of `main` in `branches` when the production branch is `master`.
- No `workflow_run` trigger on "Laravel Pint". It was for the projects whose Pint workflow pushed a "Fix styling" commit; Pint only checks now (see [Checks](#checks)). With Pint on pull requests, the trigger would even rebuild `deploy-dev` after each of its runs on the release pull request, whose head branch is `dev`.
- Then point the Forge site at `deploy` (production) or `deploy-dev` (staging).

### Sentry source maps

The build runs in CI, so the source maps can only be uploaded from there. Pass the token as a secret and name the organisation and the project:

```yaml
jobs:
  build:
    uses: witify/workflows/.github/workflows/deploy-branch.yml@v1
    with:
      sentry-org: witify
      sentry-project: acme-frontend
    secrets:
      SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
```

- The build sees `SENTRY_AUTH_TOKEN`, `SENTRY_ORG` and `SENTRY_PROJECT` as environment variables. The project's build does the upload: `@sentry/vite-plugin` (or `@sentry/webpack-plugin` for Laravel Mix) last in the plugins, `build.sourcemap: "hidden"`, enabled only when the token is set.
- The token is a Sentry **organisation token** (Settings → Developer Settings → Organization Tokens), stored as the `SENTRY_AUTH_TOKEN` secret of the GitHub organisation, or of the repository. Pass it explicitly as above, not with `secrets: inherit`.
- A token without `sentry-org` and `sentry-project` fails the run before the build.
- With the token, every `*.map` file under `paths` is deleted before the commit: a map left behind by a failed or partial upload is never served from the deploy branch.
- Without the token, nothing changes: no upload, no deletion.

### Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `production-branch` | the default branch | Branch deployed to production. |
| `staging-branch` | `dev` | Branch deployed to staging. Empty means no staging deploy. |
| `production-deploy-branch` | `deploy` | Branch the production build is pushed to. |
| `staging-deploy-branch` | `deploy-dev` | Branch the staging build is pushed to. |
| `build-command` | `npm run build` (`pnpm run build` with pnpm) | Command that builds the assets: `npm run production` for Laravel Mix. |
| `package-manager` | `pnpm` with a `pnpm-lock.yaml`, else `npm` | `npm` or `pnpm`. |
| `pnpm-version` | `10` | pnpm version, when `package.json` has no `packageManager` field. |
| `apt-packages` | none | System packages installed before the dependencies, separated by spaces (`libpng-dev` for native npm packages). |
| `paths` | `public/build public/sw.js public/workbox-*.js` | Built files and folders to commit, separated by spaces. Globs are allowed; paths that do not exist are skipped. Laravel Mix: `public/css public/js public/mix-manifest.json`. |
| `node-version` | `.nvmrc`, else `24` | Node version. |
| `composer` | `false` | Install the composer dependencies before the build, for assets imported from `vendor/` (Ziggy, the Vue pages of the `witify/*` packages). |
| `php-lint` | `false` | Refuse to publish a build while a PHP file does not parse (`php -l` on every tracked `.php` file except Blade views): two branches that each pass CI can still merge into PHP that does not parse. |
| `php-version` | `8.4` | PHP version, when `composer` or `php-lint` is true. |
| `php-extensions` | `mbstring, fileinfo, dom, mysql, imagick` | PHP extensions, when `composer` or `php-lint` is true. |
| `dry_run` | `false` | Build and list the files that would be committed, but push nothing. |

Secret: `SENTRY_AUTH_TOKEN`, optional (see [Sentry source maps](#sentry-source-maps)).

### What to know

- **Pass `production-branch` while the default branch is not the production branch** (a repository whose default branch is still `dev`). Otherwise the default is right.
- **A push to any other branch builds nothing.** The run says so and succeeds.
- **The build fails when none of the paths exists**, so a wrong `paths` or `build-command` shows as a red run instead of an empty deploy.
- **The deploy branch is force-pushed on every run**: never commit to it by hand.

## Checks

A convention, not a reusable workflow: the jobs differ from one project to the next, the triggers do not. Tests, Larastan, Pint, the frontend checks and every other check workflow trigger on pull requests only, never on `push`:

```yaml
on:
  pull_request:
    paths:
      - "**.php"
      - "composer.json"
      - "composer.lock"
      - "phpunit.xml"
      - ".env.ci"
      - ".github/workflows/run-tests.yml"
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

What runs, and when:

| Event | Checks |
| --- | --- |
| Push to a branch without a pull request | None. |
| Pull request into `dev`, or into the default branch (Dependabot, a hotfix) | Those its diff touches, once per push. |
| Merge into `dev`, or direct push to `dev` | Those the release touches, once, on the release pull request. |
| Push to the default branch | None: the release pull request checked it. |

What to know:

- **One run per commit.** A `push` trigger next to `pull_request` runs every check twice on a branch that has a pull request, and `dev` is the head branch of the release pull request. Keep no `push` trigger, on any branch.
- **The release pull request replaces the checks on `dev`.** Every push to `dev` refreshes it, and its run checks the result of merging `dev` into the default branch: a direct push to `dev`, two pull requests that each passed but break together, and a hotfix on the default branch are all covered. It needs the [GitHub App](#github-app): without it the first push of each release is not checked.
- **`paths` reads the whole pull request**, not the last push. On the release pull request a check runs as long as the release touches its files, so a failure cannot hide behind a later push that changed something else. List the workflow file itself in its `paths`.
- **No `branches` filter on `pull_request`.** Dependabot and hotfix pull requests target the default branch, and they need the checks too.
- **No required status check with `paths`.** A workflow that `paths` skips reports nothing, so a required check would wait forever. Require no check, or move the filter into the job: the workflow starts on every pull request, a first job reads the files of the pull request, and the check is skipped, which reports a success, when none matters to it.

  ```yaml
  on:
    pull_request:
    workflow_dispatch:

  jobs:
    changes:
      name: Changed files
      runs-on: ubuntu-latest
      permissions:
        pull-requests: read
      outputs:
        match: ${{ steps.filter.outputs.match }}
      steps:
        - id: filter
          env:
            GH_TOKEN: ${{ github.token }}
            REPO: ${{ github.repository }}
            PR: ${{ github.event.pull_request.number }}
            PATTERN: '\.php$|^composer\.(json|lock)$|^phpunit\.xml$|^\.env\.ci$|^(database|lang|tests)/|^\.github/workflows/run-tests\.yml$'
          run: |
            # A manual run, an unreadable list or a list GitHub cut short (3000
            # files): run the check rather than skip it.
            match=true
            if [ -n "$PR" ] && files="$(gh api --paginate "repos/$REPO/pulls/$PR/files" --jq '.[] | .filename, (.previous_filename // empty)')"; then
              if [ "$(grep -c . <<< "$files")" -lt 3000 ] && ! grep -qE "$PATTERN" <<< "$files"; then
                match=false
              fi
            fi
            echo "match=$match" | tee -a "$GITHUB_OUTPUT"

    testing:
      name: PHPUnit
      needs: changes
      # Also runs when the first job failed: only a clear "no" skips the check.
      if: ${{ !cancelled() && needs.changes.outputs.match != 'false' }}
  ```
- **Pint checks, it does not commit**: `vendor/bin/pint --test`. A "Fix styling" commit pushed by the workflow starts every check again, and the merge-commit ruleset refuses it on the default branch.
- **A project without a release pull request** (no `dev`, or no Release PR workflow) keeps a `push` trigger on its integration branch: nothing else checks what lands there.

## Versions

Projects call a major tag (`@v1`), never `@main`. A change merged to `main` reaches no project until the tag moves:

```sh
git tag v1.1.0 && git tag -f v1 && git push origin v1.1.0 && git push -f origin v1
```

Keep the inputs backward compatible within a major version. Before moving the tag, call the workflow at the commit to release from one project, with `dry_run: true`.
