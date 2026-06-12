# Research: sources/cargo/tests/testsuite/search.rs

## Purpose
This file tests `cargo search`, focusing on index/API interaction, output formatting, authentication, and redirect handling.

## Important APIs/Data Structures
- `SEARCH_API_RESPONSE`: canned crates.io-style JSON payload.
- `SEARCH_RESULTS`: expected human-readable output.
- `setup() -> RegistryBuilder`: constructs a mock HTTP registry responder for `/api/v1/crates`.
- Shared `Arc<Mutex<Vec<_>>>` state for redirect/auth forwarding assertions.

## Control Flow
Tests begin by standing up a fake registry API, then run `cargo search` with different flags and registry configurations. Coverage includes index update behavior across repeated runs, explicit `--index`, multiple query terms, quiet/color output, auth-required failures and successes, cross-origin redirect auth stripping, and same-origin redirect following.

## Dependencies
- `crate::utils::cargo_process`.
- `cargo_test_support::registry::{RegistryBuilder, Response}`.
- `crate::prelude::*` and `cargo_test_support::str`.

## Integration Points
- Exercises Cargo’s search command against registry HTTP APIs and local index metadata.
- Validates security-sensitive auth behavior on redirects.
- Checks UI conventions such as the `cargo info` hint and ANSI color emission.

## Risks
- Redirect/auth logic is subtle and security-relevant; regressions could leak tokens cross-origin.
- Output assertions are string-exact, so message-format changes will ripple through tests.

## Test/Build Signals
- Success signals include exact stdout rows for crate hits and normalized stderr notes.
- Failure signal for missing auth expects status `101` and login guidance.
- Redirect tests include explicit in-memory assertions on forwarded authorization headers.
