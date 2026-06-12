# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvld.c

## Purpose
This file is a compact runtime correctness test for LASX vector loads and replicate-load helpers. It checks direct load, indexed load, and element replication for byte, halfword, word, and doubleword widths.

## Important APIs/Data Structures
- `__m256i` is used for the in-memory source object, the expected vector image, and the produced output.
- The tested intrinsics are `__lasx_xvld`, `__lasx_xvldx`, `__lasx_xvldrepl_b`, `__lasx_xvldrepl_h`, `__lasx_xvldrepl_w`, and `__lasx_xvldrepl_d`.
- All load intrinsics take `(unsigned long *)&__m256i_op0` plus a zero offset in this file.
- `ASSERTEQ_64` performs the result check after each load.

## Control Flow
- `main` is only six cases long and has no branches or loops.
- The first two cases verify that full-vector load and indexed load reproduce the original 256-bit image exactly.
- The remaining four cases verify broadcast semantics by loading one scalar element from memory and replicating it across all lanes of the chosen width.
- Every expected result is literal, so the file reads as a direct contract table for the load builtins.

## Dependencies
- DejaGnu options: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` and `../simd_correctness_check.h`.
- Support for executing LASX runtime tests.

## Integration Points
- Bridges memory access builtins and vector result construction in the LoongArch backend.
- Serves as a runtime companion to compile-only tests that care about emitted `xvldrepl.*` mnemonics.
- Uses the standard SIMD correctness harness, so it integrates naturally into the GCC target testsuite.

## Risks
- All offsets are zero, so address-calculation corner cases are not covered.
- Alignment behavior is not stressed because the source object is stack-allocated and accessed in the simplest way.
- The file proves value correctness but not whether the backend emitted a specific load opcode variant.

## Test/Build Signals
- Runtime pass criteria are the six `ASSERTEQ_64` checks and a final `return 0`.
- The replicate-load checks are especially useful because the expected vectors make byte/halfword/word/doubleword broadcast width visible immediately.
- There are no `dg-final` assembly scans in this file.
