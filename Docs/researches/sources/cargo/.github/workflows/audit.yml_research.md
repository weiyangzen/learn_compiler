# Research: sources/cargo/.github/workflows/audit.yml

## Purpose
This workflow runs supply-chain and policy checks on Cargo's Rust dependency graph. It focuses on security advisories plus policy checks for banned crates, licenses, and sources.

## Important APIs/Data Structures
- Triggers on pull requests touching any `Cargo.toml` or `Cargo.lock`, plus pushes to `master`.
- Single `cargo_deny` job uses a matrix over `checks` values: `advisories` and `bans licenses sources`.
- Uses pinned GitHub Actions revisions for checkout and `cargo-deny`.

## Control Flow
- On an eligible event, GitHub starts the matrix job on `ubuntu-latest`.
- The repository is checked out.
- `EmbarkStudios/cargo-deny-action` runs `cargo deny check <matrix value>` with stable Rust.
- Advisory failures are marked `continue-on-error` so newly published advisories do not hard-fail CI immediately.

## Dependencies
- Depends on GitHub Actions runners and pinned marketplace actions.
- Depends on Cargo manifests and lockfiles being present.
- Depends on whatever `cargo-deny` policy files exist elsewhere in the Cargo repo.

## Integration Points
- Gates dependency updates and lockfile changes before merge.
- Supplements the main CI workflow by focusing on third-party dependency policy rather than compilation or tests.

## Risks
- `continue-on-error` for advisories avoids surprise breakage but can hide urgent vulnerabilities if humans stop watching the warning.
- Path filtering means non-manifest changes that indirectly affect dependency policy will not trigger this workflow on PRs.

## Test/Build Signals
- Signal is pass/fail status of `cargo deny` checks.
- Pushes to `master` provide a periodic full-branch policy check even without a pull request context.
