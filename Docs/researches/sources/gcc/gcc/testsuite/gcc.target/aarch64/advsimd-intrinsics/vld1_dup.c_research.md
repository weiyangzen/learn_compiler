# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vld1_dup.c

## Purpose
This file verifies duplicate-load intrinsics by loading a chosen scalar from `buffer_dup` and replicating it across every lane. It uses source-local expected data rather than delegating all semantics to a generic template.

## Important APIs/Data Structures
Important APIs/data structures include expected-data tables such as `expected0`, `expected1`, `expected2`; tested intrinsics none spelled out in this file. The file relies on the shared reference macros from `arm-neon-ref.h` and `compute-ref-data.h` when vector setup, storage, or comparison needs to be normalized across types.

## Control Flow
Control flow centers on none spelled out in this file. The harness loads source buffers, executes the targeted intrinsic set, stores the result back to the shared `result` arrays or scalar temporaries, and then checks against precomputed expectations. In this file, result buffers are checked through the shared result-comparison macros; mismatches terminate via `abort()`; the shared result buffers are reset between scenarios.

## Dependencies
Dependencies are `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`. Feature gating comes from local preprocessor guards such as `__ARM_FEATURE_FMA`, `__aarch64__`, or FP16 feature macros. This keeps unsupported variants out of the compile or runtime path.

## Integration Points
The integration point is GCC’s AdvSIMD testsuite harness: these files bind ACLE intrinsics to the shared reference buffers and checkers, so they simultaneously cover builtin lowering, vector tuple layout when relevant, and the observable result contract expected by DejaGnu runtime tests.

## Risks
The major risk is brittleness in exact bit-pattern expectations, especially for FP16/FMA cases and special floating-point values. Several files also compress repeated scenarios behind local macros, so a single macro mistake can skew many cases while still leaving the source visually repetitive.

## Test/Build Signals
Runtime test. `main` executes the local harness and treats any mismatch as fatal via `abort()` or a nonzero return path.
