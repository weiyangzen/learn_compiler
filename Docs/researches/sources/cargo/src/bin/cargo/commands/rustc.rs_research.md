# Research: sources/cargo/src/bin/cargo/commands/rustc.rs

## Purpose
This file implements `cargo rustc`, allowing callers to compile a single package while passing extra flags directly to `rustc` or requesting certain compiler information.

## Important APIs/data structures
The important APIs are `cli()` and `exec`. Key data structures are the shared compile options, `PRINT_ARG_NAME`, `CRATE_TYPE_ARG_NAME`, and the optional `target_rustc_args` / `target_rustc_crate_types` fields populated on compile options.

## Control flow
`exec` loads the workspace, infers a legacy intent from the selected profile, builds single-package compile options, normalizes `check` profile back to `dev`, captures trailing rustc args, optionally unstable-gates and serves `ops::print`, otherwise deduplicates requested crate types and calls `ops::compile`.

## Dependencies
It depends on `cargo::ops`, shared compile-option builders, and common target/profile/feature parsing. The crate-type handling uses a local `HashSet` to preserve uniqueness while accepting comma-separated and repeated values.

## Integration points
This command integrates tightly with the generic compilation backend while exposing lower-level compiler customization. Its legacy profile-to-intent mapping is also an integration point with historical Cargo CLI behavior.

## Risks
Passing extra compiler flags is inherently brittle because it couples CLI behavior to rustc semantics. The legacy intent inference and special handling for the `check` profile are maintenance hazards because they encode older behavior in a command that already exposes low-level overrides.

## Test/build signals
There are no inline tests. The strongest signals are successful single-package compile-option construction, explicit unstable gating for `--print`, and correct forwarding of custom rustc args and crate types.
