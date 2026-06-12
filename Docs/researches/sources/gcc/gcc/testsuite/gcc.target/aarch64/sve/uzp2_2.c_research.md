# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/uzp2_2.c

## Purpose
This file is a GCC testsuite `assemble` case covering SVE `uzp2` shuffle recognition from `__builtin_shuffle` patterns under `gcc.target/aarch64/sve`.
The file uses `check-function-bodies` patterns to verify that large constant shuffle masks collapse directly to the targeted `uzp` instruction forms.

## Important APIs/data structures
Primary functions/macros under test: qi_uzp2_h, __builtin_shuffle, qi_uzp2_h_two_op, qi_uzp2_s, qi_uzp2_s_two_op, qi_uzp2_d, qi_uzp2_d_two_op, hi_uzp2_s, hi_uzp2_s_two_op, hf_uzp2_s, and 11 more.
Macro layer: PERM0, PERM1, PERM2, PERM3, PERM4, PERM5, PERM6.
Builtins or intrinsics referenced directly: __builtin_shuffle.
Attributes steering codegen or test shape: vector_size(128, vector_size(64, vector_size(32.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 0 `for` loops and 0 explicit `if` conditions after macro expansion.
There is almost no dynamic branching in the compile test itself; the meaningful flow is the compile-time permutation mapping expressed through `__builtin_shuffle` masks.

## Dependencies
Toolchain configuration is driven by DejaGnu options such as: -O -msve-vector-bits=2048 -mlittle-endian --save-temps.
DejaGnu execution mode markers: assemble target aarch64_asm_sve_ok.
Permutation cases depend on GCC's `__builtin_shuffle` front-end semantics and its lowering to AArch64 vector permute patterns.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
Shuffle-oriented files connect generic vector builtins or ACLE vector types to backend recognition of `uzp` and `tbl` idioms.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Permutation masks are brittle: endianness assumptions, overrange index handling, or incorrect table-width selection can silently permute the wrong lanes.

## Test/build signals
Declared DejaGnu mode: assemble target aarch64_asm_sve_ok.
Key options: -O -msve-vector-bits=2048 -mlittle-endian --save-temps.
Build validation is primarily structural, using 1 function-body pattern check(s).
