# Research: sources/cargo/tests/testsuite/logout.rs

## Purpose
This file tests `cargo logout` token removal for default registries, alternate registries, config-selected default registries, and nightly asymmetric-token credentials. It ensures logout edits local storage only and reports idempotent "not currently logged in" behavior on repeat runs.

## Important APIs and Data Structures
The main helper is `simple_logout_test`, which reuses `super::login::check_token` to assert credential state before and after each command. It uses `cargo_process`, `TestRegistry`, `paths`, `registry::{init, alt_init}`, and direct writes to `.cargo/config.toml` and `.cargo/credentials.toml`.

## Control Flow
`simple_logout_test` checks initial token presence, runs `cargo logout`, verifies the removal message and follow-up note, confirms the token is gone, then runs the command again to assert the idempotent "not currently logged in" path. The file applies that helper to the unconfigured default registry and an alternate registry, then adds a special-case test for `registry.default` and a nightly-only test for asymmetric secret-key removal.

## Dependencies
This file depends on the testsuite prelude, login helper reuse, registry setup helpers, and direct filesystem writes through `cargo_util::paths`. Nightly asymmetric-token behavior is also required for the last test.

## Integration Points
The suite validates the interaction between command-line registry selection, config-driven default registry selection, local credential storage layout, and user-facing guidance about server-side revocation. Reusing `check_token` links `logout` semantics directly to the same persistence contract tested in `login.rs`.

## Risks
Because logout is a destructive credentials operation, incorrect behavior here would be user-visible and security-relevant. The tests also pin exact message wording, including the revocation note, so UX copy changes will surface immediately.

## Test/Build Signals
Signals are the before/after credential assertions plus exact stderr snapshots for removal and already-logged-out cases. There is no build path; success is correct local state mutation and correct CLI messaging.
