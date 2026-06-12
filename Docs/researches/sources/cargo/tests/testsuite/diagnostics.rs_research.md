# Research: sources/cargo/tests/testsuite/diagnostics.rs

## Purpose
This file is a narrow regression test for Cargo's manifest-rendering diagnostics. It ensures Cargo reports a malformed TOML structure cleanly instead of panicking while rendering the error.

## Important APIs/Data Structures
- `project().file(...).build()`: creates a manifest containing the malformed `[[bench.foo]]` table syntax.
- `p.cargo("check")`: uses a lightweight command that still forces manifest parsing.
- `with_status(101)` and `with_stderr_data(...)`: validate both exit code and the exact user-facing error snippet, including source span location.

## Control Flow
The single test synthesizes a package with an invalid nested bench table, runs `cargo check`, and asserts Cargo exits with a standard manifest-parse failure that highlights line 6 column 3. The main behavioral guarantee is that the renderer reaches an intelligible error message instead of triggering an internal panic.

## Dependencies
- `crate::prelude::*`.
- `cargo_test_support::{project, str}` for fixture creation and normalized stderr matching.

## Integration Points
This test sits at the boundary between manifest parsing, TOML type validation, and Cargo's diagnostic formatting layer. It specifically protects the path from parser/type error into the human-readable rendering code.

## Risks
Because the file asserts an exact error phrasing and span, changes in TOML diagnostics or Cargo's rendering format can require updates even if behavior is still correct. The deeper risk being guarded is a crash in error reporting, which would convert a user mistake into an internal error.

## Test/Build Signals
The expected signal is exit status `101` plus an error showing `invalid type: map, expected a sequence` at `Cargo.toml:6:3` under `[[bench.foo]]`. Any panic, missing span, or changed error class would indicate a regression.
