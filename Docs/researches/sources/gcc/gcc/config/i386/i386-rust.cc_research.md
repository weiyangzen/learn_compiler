# Research: sources/gcc/gcc/config/i386/i386-rust.cc

## Purpose
This file implements the x86 target hook used by GCC's Rust frontend to publish target architecture and target-feature metadata.

## Important APIs/data structures
- `ix86_rust_target_cpu_info()`: the only function in the file; it implements `TARGET_RUST_CPU_INFO` for x86.
- It defines `ADD_TARGET_INFO` as `rust_add_target_info`, includes `i386-rust-and-jit.inc`, then undefines the macro.
- Included headers:
  `tm_rust.h` supplies Rust target hook declarations and `rust/rust-target.h` supplies `rust_add_target_info`.

## Control flow
- When the Rust frontend asks the target to publish CPU info, it calls `ix86_rust_target_cpu_info()`.
- That function delegates all actual feature emission to the shared include fragment:
  each `if (TARGET_...)` branch in `i386-rust-and-jit.inc` invokes `rust_add_target_info(key, value)`.

## Dependencies
- Depends on x86 target macros (`TARGET_64BIT`, `TARGET_SSE`, etc.) being available via the normal target include stack.
- Depends on Rust frontend support headers, especially `rust/rust-target.h`, for the collector function.
- Depends on the shared feature-export fragment `i386-rust-and-jit.inc`.

## Integration points
- Connects the x86 backend to GCC Rust's target metadata hook system.
- Reuses the same feature-name source as the JIT/Rust include fragment, which reduces divergence between consumers.
- The file is compiled as target code (`#define IN_TARGET_CODE 1`), so it participates in the backend's normal target configuration environment.

## Risks
- Very small file, but behavior drift can still happen if `i386-rust-and-jit.inc` changes or if Rust expects different feature naming than the shared fragment emits.
- Missing hook registration elsewhere would make this function dead code even though it compiles cleanly.
- Because all logic is delegated to an include fragment, debugging feature mismatches requires looking across both files.

## Test/build signals
- Successful compilation proves the Rust frontend headers and x86 target environment agree on the hook signature.
- Rust target-feature tests are the meaningful runtime signal; they validate that `rust_add_target_info` receives the expected arch and feature names for a chosen `-march`/`-m` configuration.
- There are no local assertions or selftests here; coverage comes entirely from integration tests.
