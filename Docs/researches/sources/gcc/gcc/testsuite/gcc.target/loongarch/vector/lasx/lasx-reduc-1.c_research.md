# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-reduc-1.c

## Purpose
This file checks that GCC recognizes and preserves vectorizable reduction patterns for several scalar types on LASX. It uses macro-generated sum loops and scans the optimized tree dump for reduction markers.

## Important APIs/Data Structures
- `DEFINE_SUM_FUNCTION` generates reduction kernels over `int`, `float`, `long`, and `double`.
- `__builtin_assume_aligned(arr, 64)` provides alignment information to the optimizer.
- Functions under test: `sum_int_1040`, `sum_float_1040`, `sum_long_1040`, `sum_double_1040`.

## Control Flow
Each generated function:
1. Rebinds the input pointer with 64-byte alignment assumptions.
2. Initializes `sum` to zero.
3. Runs a counted loop of fixed size.
4. Accumulates `arr[i]` into `sum`.
5. Returns the final scalar reduction result.
The test inspects the optimized IR rather than final assembly.

## Dependencies
- `-O3 -funsafe-math-optimizations -mlasx -fno-unroll-loops -fdump-tree-optimized`.
- GCC's vectorizer and tree reduction recognition.

## Integration Points
- Connects alignment hints and fixed trip counts to reduction vectorization.
- Uses tree dump inspection to validate middle-end recognition before backend lowering details matter.

## Risks
- It proves reduction recognition happened, but not the exact emitted LASX instructions.
- Dump-based tests are somewhat sensitive to internal naming or pass structure changes.

## Test/Build Signals
- `scan-tree-dump-times "\\.REDUC_PLUS" 4 "optimized"` is the main acceptance criterion.
- Four hits correspond to the four generated reduction functions.
