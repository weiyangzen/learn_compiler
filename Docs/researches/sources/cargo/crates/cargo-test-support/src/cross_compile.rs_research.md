# Research: sources/cargo/crates/cargo-test-support/src/cross_compile.rs

## Purpose
Supplies helper functions for Cargo tests that exercise `--target` behavior against a host/alternate architecture pair.

## Important APIs/Data Structures
- `native()` returns the build target triple embedded by the build script.
- `native_arch()` and `alternate_arch()` collapse triples into architecture labels used by tests.
- `alternate()` and `try_alternate()` provide a host-specific alternate triple.
- `unused()` returns a deliberately irrelevant placeholder target.
- `requires_target_installed(target)` checks `rustup target list --installed`.

## Control Flow
- `native` reads `env!("NATIVE_ARCH")`.
- `native_arch` pattern-matches the triple prefix and panics if called for unsupported hosts.
- `try_alternate` chooses an alternate triple based on compile-time `cfg!` for macOS, Linux, Windows MSVC, or Windows GNU.
- `alternate` unwraps `try_alternate` and assumes callers have already gated tests.
- `requires_target_installed` shells out to `rustup`; if the target is missing it panics on CI or prints a local instruction and returns `false`.

## Dependencies
- `std::env`
- `std::process::Command`
- `cargo_util::is_ci`
- Build-script-provided `NATIVE_ARCH`

## Integration Points
- Used by compare redactions and by cross-compilation tests elsewhere in the Cargo test suite.
- Depends directly on [build.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/build.rs) for `NATIVE_ARCH`.

## Risks
- Alternate-target selection is hard-coded and intentionally limited; unsupported hosts must gate tests carefully.
- Assumes `rustup` is available for target-installation checks.
- Panics if used on a host that should have been excluded earlier.

## Test/Build Signals
- CI-specific panic behavior turns missing target installation into an immediate infrastructure failure.
- The env var and target mapping logic provide quick signal when build-script wiring or host assumptions drift.
