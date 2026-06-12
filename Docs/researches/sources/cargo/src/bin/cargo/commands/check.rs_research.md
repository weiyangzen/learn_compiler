# Research: sources/cargo/src/bin/cargo/commands/check.rs

## Purpose
This file implements `cargo check`, wiring the command line into Cargo’s compile pipeline in metadata-only mode rather than full code generation.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. The most important semantic value is `UserIntent::Check { test }`, where `test` is inferred from the legacy `--profile test` behavior.

## Control flow
`exec` loads the workspace, infers whether legacy test-check mode is requested, constructs compile options with `ProfileChecking::LegacyTestOnly`, and calls `ops::compile`.

## Dependencies
It depends on shared compile-option construction from `command_prelude` and the generic `cargo::ops::compile` entrypoint. The command surface also reuses the standard target, feature, target-dir, timing, and unit-graph helpers.

## Integration points
The command integrates into the same backend compilation pipeline as `build`, but with a different intent and profile-checking mode. That lets downstream compiler planning decide to emit metadata rather than final artifacts.

## Risks
The legacy `profile == test` special case is the main maintenance hazard because it encodes historical behavior in a modern command. Any regression there changes which targets are checked and whether `--test` reaches rustc.

## Test/build signals
This file has no local tests and little local logic. Its main signal is whether the constructed compile options still drive `ops::compile` into check mode correctly.
