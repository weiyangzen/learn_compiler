# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-extract.c

## Purpose
This test checks reduction-style extraction code generation for float and double summation loops. It specifically forbids scalar element-pick instructions that would indicate poor vector lowering.

## Important APIs/Data Structures
- Functions `sum_float` and `sum_double`.
- Both iterate over an input array and accumulate into a scalar result.
- Negative assembly checks forbid `xvpickve.w` and `xvpickve.d`.

## Control Flow
- Each function initializes `res` to zero, loops from `0` to `n - 1`, and accumulates `a[i]`.
- Under `-ffast-math`, GCC is free to vectorize and reassociate the reduction.

## Dependencies
- `-O2 -ffast-math -mlasx -fno-vect-cost-model -fno-unroll-loops`.
- No helper headers.

## Integration Points
- Tests vector reduction extraction strategy rather than direct intrinsics.
- Relevant to the balance between vector accumulator reduction and scalar lane extraction in the backend.

## Risks
- The negative checks only forbid two symptoms; other suboptimal extraction strategies may still pass.
- Reduction vectorization behavior can shift across optimizer changes.

## Test/Build Signals
- `scan-assembler-not "xvpickve.w"`.
- `scan-assembler-not "xvpickve.d"`.
- Compile-only.
