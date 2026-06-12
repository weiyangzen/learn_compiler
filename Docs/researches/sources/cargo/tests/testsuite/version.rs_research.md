# Research: sources/cargo/tests/testsuite/version.rs

## Purpose
This file ensures Cargo's version-reporting commands are robust, low-dependency, and stable across common flag spellings and degraded local configuration.

## Important APIs/Data Structures
- `project().build()` supplies a minimal workspace context.
- `cargo::version()` is used as the canonical expected version string.
- `p.cargo(...)` and `cargo_process(...)` execute `version`, `--version`, `-V`, and verbose `-vV`.
- Environment overrides such as `PATH=""` and malformed `.cargo/config.toml` files simulate hostile startup conditions.

## Control Flow
- `simple` checks that `cargo version`, `cargo --version`, and `cargo -V` all print the same canonical single-line version.
- `version_works_without_rustc` strips `PATH` to prove version reporting does not require locating `rustc`.
- Two more tests show that malformed config TOML and invalid `build.target-dir` settings must not prevent version reporting.
- `verbose` exercises `-vV` and validates the multi-line metadata block without pinning every field exactly.

## Dependencies
- Uses `crate::prelude::*`, `crate::utils::cargo_process`, and `cargo_test_support::project`.
- Indirectly depends on Cargo startup, config loading, and version metadata plumbing.

## Integration Points
- Protects the CLI surface often used by bug reporters, scripts, package managers, and support tooling before any real build context exists.
- Ensures error-tolerant startup behavior even when user configuration is broken.

## Risks
- The verbose output includes environment- and build-derived fields, so the test intentionally uses placeholder matching; over-tightening would make it brittle.
- Startup behavior around config parsing can regress when initialization order changes, since these tests rely on version output bypassing nonessential validation.

## Test/Build Signals
- Expected outputs are plain stdout strings derived from `cargo::version()`.
- The negative-environment tests passing without explicit assertions are themselves the signal that no startup crash occurred.
- `-vV` acts as a smoke test for richer metadata assembly rather than strict field-by-field validation.
