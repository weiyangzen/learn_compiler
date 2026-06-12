# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/unpacked_fcm_combines_2.c

## Purpose
This file is a GCC testsuite `compile` case covering SVE predicate-combine canonicalization around unpacked `fcm` comparisons under `gcc.target/aarch64/sve`.
It reuses the sibling `_1.c` kernels and tightens the expected instruction mix, typically checking predicate width choices, exact opcode counts, or elimination of redundant `ptrue` setup.

## Important APIs/data structures
Macro layer: TEST_FCM_NOR, GT.
Builtins or intrinsics referenced directly: __builtin_isunordered.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 1 `for` loops and 0 explicit `if` conditions after macro expansion.
The hot path is a single elementwise loop whose comparison or arithmetic expression is deliberately simple so the backend can select one unpacked SVE instruction family per lane width.

## Dependencies
Direct source/header dependencies: <stdint.h>.
Sibling test relationships implied by filename: unpacked_fcm_combines_1.c.
Toolchain configuration is driven by DejaGnu options such as: -O2 -ftree-vectorize -moverride=sve_width=2048 --param=aarch64-autovec-preference=sve-only -fno-trapping-math.
DejaGnu execution mode markers: compile.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
These tests sit on the boundary between front-end vector syntax or builtins, tree vectorization, and AArch64 SVE backend pattern selection for unpacked lane shapes.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Unpacked-operation cases are sensitive to fast-math and trapping-math flags, so small optimizer changes can flip between direct SVE compares/arithmetic and more conservative expansion.

## Test/build signals
Declared DejaGnu mode: compile.
Key options: -O2 -ftree-vectorize -moverride=sve_width=2048 --param=aarch64-autovec-preference=sve-only -fno-trapping-math.
Build validation is primarily structural, using 6 assembler scan directive(s).
