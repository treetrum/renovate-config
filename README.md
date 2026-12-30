# treetrum Renovate config

This repository stores the shared Renovate preset used by multiple repositories.

## Usage

In each consumer repository, set the Renovate config to:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>treetrum/renovate-config"]
}
```

Renovate loads `default.json` from this repository automatically.

## Notable defaults

- npm dependencies are pinned by default.
- Updates have a one-day minimum release age. Docker updates without release timestamps are allowed through instead of remaining pending indefinitely.
- npm and Bun minor and patch updates are grouped into one PR per repo, raised overnight (Sydney time).
- Security fixes get their own PR straight away, ignoring the schedule, grouping and release age. They come from OSV (direct dependencies) and, where enabled on the repo, Dependabot alerts.
- PRs are only rebased when they conflict, so automerged updates may not have been tested against the latest `main`.
- Baseline policy for all updates: no automerge and request `@treetrum` as reviewer.
- Exceptions:
  - All patch updates, including Docker and npm dependencies, are set to automerge after required status checks pass, with reviewer assignment skipped.
  - npm and Bun-managed minor updates are set to automerge after required status checks pass, with reviewer assignment skipped.
  - pnpm package-manager updates are set to automerge after required status checks pass, with reviewer assignment skipped.
