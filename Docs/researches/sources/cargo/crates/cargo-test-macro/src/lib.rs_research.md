# Research: sources/cargo/crates/cargo-test-macro/src/lib.rs

## Purpose
Implements the `#[cargo_test]` procedural attribute that wraps tests with Cargo-specific sandbox setup and compile-time ignore logic based on environment, toolchain channel, installed commands, and platform constraints.

## Important APIs/Data Structures
- `cargo_test(attr, item) -> TokenStream`: the proc-macro entry point.
- `split_rules`: token-level parser that turns comma-separated macro arguments into normalized strings.
- `VERSION: LazyLock<(u32, bool)>`: caches `rustc` minor version and nightly/dev status.
- Helper functions `version`, `check_command`, `has_command`, `has_rustup_stable`, `is_ci`.

## Control Flow
- `cargo_test` parses attribute rules like `nightly`, `requires="git"`, `>=1.64`, `container_test`, or `ignore_windows="reason"`.
- It computes whether the test should be ignored and accumulates implicit ignore reasons.
- Some rules require an explicit `reason=...`; missing reasons trigger a compile-time panic.
- The macro emits `#[test]` unconditionally and conditionally emits `#[ignore = "..."]`.
- It then token-scans the input function, finds the function body, and prepends boilerplate that calls `cargo_test_support::paths::test_dir` and `init_root` to create the per-test sandbox guard.
- Runtime helpers inspect `rustc -V`, current `PATH`, and sometimes `rustup` to determine gating conditions.

## Dependencies
- `proc_macro::*`
- `std::path::Path`
- `std::process::Command`
- `std::sync::LazyLock`

## Integration Points
- The injected code depends directly on `cargo_test_support::paths`.
- Tests annotated with this attribute gain isolated filesystem roots and normalized environment setup via the support crate.
- The macro’s command-detection logic assumes host tools like `rustc`, optionally `rustup`, `docker`, `hg`, `lldb`, or custom requested tools.

## Risks
- Gating is decided at macro expansion/compile time, so changes in the environment do not trigger automatic rebuilds; the source comments call this out explicitly.
- The macro does manual token processing rather than using `syn`, which keeps dependencies low but makes parsing more brittle.
- It panics on unknown rules or malformed literals, so user errors surface as compile-time failures rather than recoverable diagnostics.

## Test/Build Signals
- Any `#[cargo_test]` usage in downstream crates exercises the injected boilerplate path.
- The runtime checks against `rustc`, `PATH`, and CI environment variables are part of the effective build/test contract for Cargo’s testsuite.
