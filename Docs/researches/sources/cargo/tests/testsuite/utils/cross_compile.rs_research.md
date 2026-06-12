# Research: sources/cargo/tests/testsuite/utils/cross_compile.rs

## Purpose
This utility file centralizes environment detection for cross-compilation tests. It decides whether cross-target tests should run at all and whether cross-built executables can be executed on the current host, while producing one informative failure when setup is missing instead of cascading failures across the suite.

## Important APIs/Data Structures
- Global state:
  - `CAN_RUN_ON_HOST: AtomicBool`
  - internal `CAN_BUILD_CROSS_TESTS: AtomicBool`
  - `CHECK: Once`
  - `HAVE_WARNED: AtomicBool`
- Public APIs:
  - `disabled() -> bool`
  - `can_run_on_host() -> bool`
- `alternate()` from `cargo_test_support::cross_compile`: chooses the non-host target triple used for testing.
- Temporary fixture creation via `project()`, `basic_manifest(...)`, and `main_file(...)`.
- `ProcessError` downcasting is used to fold underlying command failure text into the synthesized panic message.

## Control Flow
`disabled()` is the main gate:
1. Return `true` immediately if `CFG_DISABLE_CROSS_TESTS=1`.
2. Skip known unsupported host situations:
   - `aarch64-unknown-linux-*`,
   - non-macOS/non-Linux/non-MSVC Windows hosts.
3. Use a `Once` guard to attempt a one-time build/run of a minimal cross-target project.
4. If building succeeds, mark cross tests as enabled and return `false`.
5. If building fails:
   - allow exactly one caller to panic with a long diagnostic explaining how to install support,
   - all later callers return `true` so the rest of the cross suite is skipped quietly.

During the probe, `cargo build --target <alternate>` sets the build-capable flag and `cargo run --target <alternate>` sets `CAN_RUN_ON_HOST` if execution works.

`can_run_on_host()` delegates to `disabled()`, returns `false` when tests are disabled, and otherwise asserts that the execution-capable flag was set.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::{basic_manifest, cross_compile::alternate, main_file, project}`
- `cargo_util::ProcessError`
- Standard library concurrency and process types: `AtomicBool`, `Once`, `Command`, `Output`
- `anyhow::Result` via inferred use in the probe closure

## Integration Points
- Used by higher-level tests such as cross-target doctest and runner scenarios to avoid false failures on machines without the alternate target installed.
- Integrates with Cargo invocation through fixture projects rather than reading rustup/rustc metadata directly.
- Pulls in `rustup` opportunistically to improve the human-facing error guidance when available.

## Risks
- Global mutable state means behavior depends on the first probe result in the process; that is intentional but can complicate debugging if environment state changes mid-run.
- The helper conflates two concepts:
  - ability to compile for the alternate target,
  - ability to execute that target on the host.
  It tracks both, but only some callers may care about one of them.
- Panic-based warning is deliberate and unusual; it is effective for surfacing setup issues once, but makes the first failing caller special.

## Test/Build Signals
- Positive signal: a minimal cross-target project successfully builds, which means the target std/toolchain pieces are installed.
- Secondary signal: `cargo run --target ...` succeeds, enabling tests that require actually executing cross-built artifacts.
- Negative signal: the synthesized panic message includes platform-specific installation hints and the underlying `ProcessError`, making this file a diagnostic shim as much as a capability check.
