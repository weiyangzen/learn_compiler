# Research: sources/cargo/tests/testsuite/pgo.rs

## Purpose
This file is a focused integration test for profile-guided optimization support in Cargo/rustc. It checks the full two-phase flow: build with instrumentation, run the binary to emit profile data, merge the raw data with `llvm-profdata`, and rebuild using `-Cprofile-use`.

## Important APIs/Data Structures
- `llvm_profdata() -> Option<PathBuf>` locates the `llvm-profdata` binary next to the active toolchain's libdir.
- `std::process::Command` runs `rustc --print=target-libdir` to discover toolchain layout.
- `project()` builds a small executable crate whose Fibonacci workload generates meaningful profile data.
- `cargo_test_support::process(...)` runs both the instrumented binary and `llvm-profdata merge`.
- `RUSTFLAGS` carries the low-level `-Cprofile-generate`, `-Cprofile-use`, and `-Cllvm-args=-pgo-warn-missing-function` flags.

## Control Flow
The helper first probes for `llvm-profdata`; if the tool is unavailable, the test exits early instead of failing. The test is gated so Linux runs it and other platforms ignore it due to platform-specific warning behavior and LLVM requirements. The body builds an instrumented release binary, runs it to create raw profile output under `target/pgo-data`, merges that data into `merged.profdata`, and performs a second release build with `-Cprofile-use`. The final assertion checks that the verbose rustc invocation contains the expected PGO flags and no warning noise.

## Dependencies
- `crate::prelude::*` for the test harness.
- `std::path::PathBuf` and `std::process::Command` for tool discovery and execution.
- `cargo_test_support::{project, str}` for project setup and snapshot assertions.

## Integration Points
- Cargo's propagation of `RUSTFLAGS` into rustc.
- External LLVM tooling discovery and invocation.
- Release-profile build directory layout used to locate the executable and generated profile artifacts.
- Nightly gating around unstable or CI-sensitive profiling support.

## Risks
- This test depends on toolchain layout assumptions when locating `llvm-profdata`.
- Platform-specific LLVM warnings or profile format differences can cause spurious failures, which is why the test is tightly gated.
- If Cargo changes verbose rustc formatting, the snapshot may need updates even when behavior is correct.
- The early-return behavior hides failures on environments without profiling tools, so it is more of a capability regression test than a universal invariant.

## Test/Build Signals
- A successful run compiles twice in release mode and shows the second rustc command with `-Cprofile-use` and `-Cllvm-args=-pgo-warn-missing-function`.
- The absence of extra LLVM warnings is itself a signal; the test comment explicitly treats such warnings as suspicious.
- The instrumented binary is executed out-of-band, so a failure there would show up before the second build stage.
