# Research: sources/cargo/.github/workflows/main.yml

## Purpose
This is Cargo's primary CI workflow. It orchestrates formatting, linting, tests, docs, resolver checks, MSRV validation, lockfile freshness, schema tests, benchmark smoke checks, and timing-report generation across multiple platforms and toolchains.

## Important APIs/Data Structures
- Trigger set: `pull_request` for all branches plus `merge_group`.
- Global `concurrency` key cancels superseded runs per workflow/ref pair.
- `conclusion` job is a manual aggregate gate over major jobs so failures cannot be masked as skipped success.
- Large matrix jobs encode OS, Rust channel, and secondary compilation targets for `test` and `clippy`.
- Helper scripts under `ci/` are part of the workflow contract: `dump-environment.sh`, `clean-test-output.sh`, `fetch-smoke-test.sh`, and `validate-version-bump.sh`.

## Control Flow
- Lightweight jobs run early: `rustfmt`, `clippy`, `stale-label`, `lint-docs`, `lockfile`, and `check-version-bump`.
- The `test` matrix provisions toolchains and targets, installs platform-specific dependencies, runs Cargo's main test suite, clears disk-heavy output between phases, exercises gitoxide mode, checks one benchmark path, validates the `capture` bench tool, and runs a fetch smoke test.
- Specialized jobs validate schemas, resolver tests, a dedicated gitoxide run, nightly `build-std`, docs generation and link checking, MSRV via `cargo hack`, typos checking, and build-analysis timing reports.
- `conclusion` always runs unless manually canceled and uses `jq` over `needs` to fail if any required upstream job did not succeed.

## Dependencies
- Depends on GitHub-hosted Linux, macOS, Windows, and ARM runners.
- Depends on Rustup components such as `clippy`, `rustfmt`, `rust-docs`, `rust-src`, `llvm-tools-preview`, and `rustc-dev`.
- Depends on external tools fetched at runtime, including `cargo-semver-checks`, `mdBook`, and Rust's `linkcheck.sh`.
- Depends heavily on repository subcommands and xtasks such as `cargo stale-label`, `cargo lint-docs`, `cargo bump-check`, `cargo build-man`, and `cargo report timings`.

## Integration Points
- Encodes the supported platform/toolchain surface for Cargo development.
- Exercises the benchmark crates listed in this subset through `cargo test -p benchsuite --all-targets -- cargo` and `cargo check -p capture`.
- Uses the top-level workspace, lockfile, scripts, and docs content as inputs for release quality checks.

## Risks
- The workflow is operationally complex and sensitive to runner disk limits, which is why it repeatedly removes `target/tmp`.
- Several steps fetch binaries or scripts from external URLs, creating network and supply-chain exposure even when revisions are pinned.
- The `conclusion` job must be kept in sync with the `needs` list; omissions can accidentally weaken branch protection.

## Test/Build Signals
- Primary signal set for the repository: formatting, Clippy, unit/integration tests, docs, MSRV, resolver correctness, and typo checks all surface here.
- Benchmark-related signal is intentionally reduced to smoke-level coverage instead of full benchmark execution.
- Artifact generation from `report-timings` provides an HTML timing report for performance-oriented inspection.
