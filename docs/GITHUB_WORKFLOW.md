# CPS SPORTS — GitHub Workflow

## Branch strategy

- `main`: verified release state.
- `develop`: integration branch.
- `feature/*`: scoped source, asset, interaction and quality changes.

Commit cohesive changes with descriptive messages. Use regular non-fast-forward merges where preserving branch context is useful.

## Change process

1. Branch from `develop`.
2. Commit a cohesive improvement with a descriptive conventional-commit message.
3. Run `npm run check`, `npm test`, and `npm run build`.
4. Open a pull request in GitHub after pushing the branch.
5. Review and merge it into `develop`, then release to `main` after verifying the integration.

For review on GitHub, push a feature branch and open a pull request. Local merge commits and GitHub pull requests are distinct operations.

The publisher script targets the existing `xuanz3/CPS-Sports` repository, checks the remote history, and pushes `main`, `develop` and tags without force-pushing. GitHub authentication may require a browser sign-in.
