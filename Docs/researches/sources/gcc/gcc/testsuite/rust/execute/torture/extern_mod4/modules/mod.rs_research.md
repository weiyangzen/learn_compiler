# Research: sources/gcc/gcc/testsuite/rust/execute/torture/extern_mod4/modules/mod.rs

## Purpose
This file is a `module source` under `gcc/testsuite/rust/execute/torture` that locks down cross-file module resolution and extern-call interaction. It declares crate-level attributes such as feature(no_core), no_core to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on return_12.

## Important APIs/data structures
- Enabled unstable features: no_core.
- Function definitions present in the file: return_12.

## Control flow
- Control flow is organized around helper items that a sibling file or macro expansion ultimately drives.

## Dependencies
- Frontend dependencies include unstable features no_core, which means the testcase is tied to compiler support for those gated capabilities.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- As a `mod.rs` file, its integration point is being loaded by a parent `mod` declaration rather than executed on its own.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the cross-file module resolution and extern-call interaction contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.

## Test/build signals
- No additional file-local signal was detected.
