# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-vec-init-2.c

## Purpose
This file checks how GCC lowers `__builtin_shufflevector` when combining two 128-bit vectors into one 256-bit LASX vector across several element types.

## Important APIs/Data Structures
- Vector typedef pairs for 128-bit and 256-bit widths: `v16qi`/`v32qi`, `v8hi`/`v16hi`, `v4si`/`v8si`, `v2di`/`v4di`, `v4sf`/`v8sf`, `v2df`/`v4df`.
- Global source vectors `a_*` and `b_*`.
- Functions `foo_v32qi`, `foo_v16qi`, `foo_v8si`, `foo_v4di`, `foo_v8sf`, and `foo_v4df`.

## Control Flow
Each function returns a `__builtin_shufflevector` expression that alternates elements from the two 128-bit source vectors. There is no loop or branching; the test purely exercises compile-time shuffle lowering into 256-bit vector loads/assembly.

## Dependencies
- `-O3 -fno-vect-cost-model -mlasx`.
- GCC support for `__builtin_shufflevector`.
- LASX vector load/codegen support.

## Integration Points
- Connects frontend generic vector shuffle expressions to LoongArch-specific 256-bit vector formation.
- Covers integer and floating-point element types with the same conceptual operation.

## Risks
- The file only checks aggregate load count, not the exact shuffle instruction sequence.
- A different but valid lowering strategy with a changed load count could trip the test.

## Test/Build Signals
- `scan-assembler-times "vld\\t" 12` is the only explicit assertion.
- Six functions each contribute to the expected total load behavior.
