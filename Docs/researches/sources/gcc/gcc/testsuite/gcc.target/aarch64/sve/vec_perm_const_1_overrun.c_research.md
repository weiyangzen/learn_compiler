# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/vec_perm_const_1_overrun.c

## Purpose
This file is a GCC testsuite `compile` case covering vector permutation lowering through `__builtin_shuffle` and `tbl`/shuffle selection under `gcc.target/aarch64/sve`.
The compile-time file verifies that the selected permutation shape maps onto efficient SVE table lookup or shuffle instructions for each vector width.

## Important APIs/data structures
Primary functions/macros under test: VEC_PERM_CONST_OVERRUN.
Macro layer: VEC_PERM_CONST_OVERRUN.
Builtins or intrinsics referenced directly: __builtin_shuffle.
Attributes steering codegen or test shape: vector_size (32.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 0 `for` loops and 0 explicit `if` conditions after macro expansion.
There is almost no dynamic branching in the compile test itself; the meaningful flow is the compile-time permutation mapping expressed through `__builtin_shuffle` masks.

## Dependencies
Direct source/header dependencies: <stdint.h>.
Toolchain configuration is driven by DejaGnu options such as: -O -msve-vector-bits=256.
DejaGnu execution mode markers: compile.
Permutation cases depend on GCC's `__builtin_shuffle` front-end semantics and its lowering to AArch64 vector permute patterns.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
Shuffle-oriented files connect generic vector builtins or ACLE vector types to backend recognition of `uzp` and `tbl` idioms.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Permutation masks are brittle: endianness assumptions, overrange index handling, or incorrect table-width selection can silently permute the wrong lanes.

## Test/build signals
Declared DejaGnu mode: compile.
Key options: -O -msve-vector-bits=256.
Build validation is primarily structural, using 4 assembler scan directive(s).
