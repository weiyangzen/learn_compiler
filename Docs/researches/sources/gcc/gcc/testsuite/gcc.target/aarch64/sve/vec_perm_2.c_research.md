# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/vec_perm_2.c

## Purpose
This file is a GCC testsuite `compile` case covering vector permutation lowering through `__builtin_shuffle` and `tbl`/shuffle selection under `gcc.target/aarch64/sve`.
The compile-time file verifies that the selected permutation shape maps onto efficient SVE table lookup or shuffle instructions for each vector width.

## Important APIs/data structures
Primary functions/macros under test: test8, test16.
Builtins or intrinsics referenced directly: __builtin_shuffle.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 0 `for` loops and 0 explicit `if` conditions after macro expansion.
There is almost no dynamic branching in the compile test itself; the meaningful flow is the compile-time permutation mapping expressed through `__builtin_shuffle` masks.

## Dependencies
Direct source/header dependencies: <arm_sve.h>.
Toolchain configuration is driven by DejaGnu options such as: -O2 -msve-vector-bits=2048.
The source depends on Arm ACLE SVE type definitions from `<arm_sve.h>`.
Permutation cases depend on GCC's `__builtin_shuffle` front-end semantics and its lowering to AArch64 vector permute patterns.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
Shuffle-oriented files connect generic vector builtins or ACLE vector types to backend recognition of `uzp` and `tbl` idioms.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Permutation masks are brittle: endianness assumptions, overrange index handling, or incorrect table-width selection can silently permute the wrong lanes.

## Test/build signals
Key options: -O2 -msve-vector-bits=2048.
Build validation is primarily structural, using 4 assembler scan directive(s) and 1 function-body pattern check(s).
