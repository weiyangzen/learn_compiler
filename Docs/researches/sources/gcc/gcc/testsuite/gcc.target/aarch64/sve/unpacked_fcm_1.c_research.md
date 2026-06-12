# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/unpacked_fcm_1.c

## Purpose
This file is a GCC testsuite `compile` case covering unpacked SVE floating-point `fcm` vector lowering under `gcc.target/aarch64/sve`.
It defines loop-shaped kernels that should be recognized as unpacked SVE operations rather than expanded into scalar element handling.

## Important APIs/data structures
Macro layer: UNLT, UNLE, UNGT, UNGE, UNEQ, EQ, NE, LE, LT, GE, and 7 more.
Builtins or intrinsics referenced directly: __builtin_isgreaterequal, __builtin_isgreater, __builtin_islessequal, __builtin_isless, __builtin_islessgreater, __builtin_isunordered.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 1 `for` loops and 0 explicit `if` conditions after macro expansion.
The hot path is a single elementwise loop whose comparison or arithmetic expression is deliberately simple so the backend can select one unpacked SVE instruction family per lane width.

## Dependencies
Direct source/header dependencies: <stdint.h>.
Toolchain configuration is driven by DejaGnu options such as: -O2 -ftree-vectorize -moverride=sve_width=2048 --param=aarch64-autovec-preference=sve-only -fno-schedule-insns -fno-schedule-insns2.
DejaGnu execution mode markers: compile.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
These tests sit on the boundary between front-end vector syntax or builtins, tree vectorization, and AArch64 SVE backend pattern selection for unpacked lane shapes.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Unpacked-operation cases are sensitive to fast-math and trapping-math flags, so small optimizer changes can flip between direct SVE compares/arithmetic and more conservative expansion.

## Test/build signals
Declared DejaGnu mode: compile.
Key options: -O2 -ftree-vectorize -moverride=sve_width=2048 --param=aarch64-autovec-preference=sve-only -fno-schedule-insns -fno-schedule-insns2.
Build validation is primarily structural, using 1 function-body pattern check(s).
