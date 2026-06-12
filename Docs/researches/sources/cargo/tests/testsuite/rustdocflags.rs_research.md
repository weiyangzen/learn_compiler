# Research: sources/cargo/tests/testsuite/rustdocflags.rs

## Purpose
This file validates how Cargo sources, parses, and applies custom rustdoc flags. It covers environment variables, config files, doctest invocation, whitespace parsing, target-specific rustdocflags, and the separation between rustdoc flags and rustc flags.

## Important APIs/data structures
- `project()`: the main harness for simple docs/doctest packages and `.cargo/config.toml` setups.
- `rustc_host()` / `rustc_host_env()`: helpers used to construct target-triple specific config keys and environment variable names.
- `RUSTDOCFLAGS` and `CARGO_TARGET_<TRIPLE>_RUSTDOCFLAGS`: the primary env surfaces under test.
- `str![[...]]`: stderr/stdout snapshots for rustdoc command lines and doctest output.

## Control flow
- The first tests establish the two input sources: `RUSTDOCFLAGS` from the environment and `build.rustdocflags` from config.
- `bad_flags` verifies Cargo forwards invalid flags through to rustdoc rather than intercepting them, allowing rustdoc to emit the failure.
- `rerun` proves rustdocflags participate in fingerprinting: unchanged flags yield a fast `[FINISHED]` path, changed flags trigger a new `[DOCUMENTING]` step.
- Two doctest-focused cases ensure `cargo test --doc` passes rustdoc flags through and does not accidentally duplicate them.
- A misspelling guard warns on `RUSTDOC_FLAGS`, mirroring other Cargo env-var lint behavior.
- `whitespace` checks splitting semantics, including newline, tab, and non-breaking-space handling, and disables argfile mode for the direct whitespace parse case.
- The remaining tests explore precedence by target scope: ordinary target rustflags must not affect docs, while target-cfg and target-triple rustdocflags should override `build.rustdocflags` and also propagate to doctests.

## Dependencies
- Internal prelude and project helper APIs.
- Host-target helpers from `cargo_test_support`.
- The test harness feature `env_remove("__CARGO_TEST_FORCE_ARGFILE")` to force direct environment parsing behavior in one case.

## Integration points
- Cargo config parsing for `build.rustdocflags`, `target.'cfg(...)'.rustdocflags`, and `target.<triple>.rustdocflags`.
- Environment-variable decoding and linting for rustdoc flag inputs.
- Doctest execution path in `cargo test --doc`, which invokes rustdoc in test mode.
- Fingerprinting of documentation units when rustdoc flags change.

## Risks
- Flag parsing around whitespace and argfiles is easy to regress because behavior differs between direct env splitting and argfile expansion.
- The suite depends on exact rustdoc command fragments, so command assembly refactors can cause churn.
- Target-specific precedence is subtle; mixing `build.rustdocflags` and target-level overrides could regress silently without these tests.
- Doctest flag duplication is a classic integration bug because `cargo test --doc` passes through multiple layers before reaching rustdoc.

## Test/build signals
- Stderr snapshots showing `[RUNNING] \`rustdoc ...\`` are the main proof that the intended flags reached rustdoc.
- `rerun` distinguishes cached and rebuilt doc units through `[FINISHED]` versus `[DOCUMENTING]`.
- Doctest cases assert actual test success output, proving the cfg flags were effective inside doctest compilation/execution.
- Warning snapshots for `RUSTDOC_FLAGS` confirm Cargo’s env-var lint path remains intact.
