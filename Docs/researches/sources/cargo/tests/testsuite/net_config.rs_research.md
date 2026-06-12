# Research: sources/cargo/tests/testsuite/net_config.rs

## Purpose
This file verifies that Cargo loads network-related configuration from `.cargo/config.toml`, especially retry counts and timeout behavior for failing network requests.

## Important APIs/Data Structures
- `project()` to create a package with a deliberately unreachable git dependency.
- `.cargo/config.toml` snippets with `[net] retry=1` and `[http] timeout=1`.
- `p.cargo("check -v")` / `p.cargo("check -v -j 1")` to surface verbose retry warnings.
- `with_stderr_data(...)` to assert retry countdown output.

## Control Flow
Both tests create a package with a git dependency pointed at `127.0.0.1:11`, guaranteeing a quick failure. One test sets `net.retry=1` and checks that Cargo only reports one remaining retry. The other leaves retry at its default and checks that multiple retry warnings appear.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::{project, str}`

## Integration Points
The file exercises Cargo's config loading, HTTP timeout handling, retry policy for git-backed network failures, and verbose diagnostic formatting.

## Risks
These tests are sensitive to wording changes in network warnings and to timing behavior around failure/retry paths. If Cargo changes its retry defaults, the expectations here must be updated.

## Test/Build Signals
The signals are nonzero exit status plus stderr warnings that reflect the configured retry budget. There is no successful build path; failure behavior is the contract being tested.
