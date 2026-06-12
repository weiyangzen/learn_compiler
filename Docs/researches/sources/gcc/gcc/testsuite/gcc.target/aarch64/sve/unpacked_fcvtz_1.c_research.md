# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/unpacked_fcvtz_1.c

## Purpose
This file is a GCC testsuite `compile` case covering unpacked SVE vector conversion lowering for `fcvtz` under `gcc.target/aarch64/sve`.
It defines loop-shaped kernels that should be recognized as unpacked SVE operations rather than expanded into scalar element handling.

## Important APIs/data structures
Primary functions/macros under test: fix_trunc_2hi2hf, fix_trunc_2uhi2hf, fix_trunc_2si2hf, fix_trunc_2usi2hf, fix_trunc_2di2hf, fix_trunc_2udi2hf, fix_trunc_4hi4hf, fix_trunc_4uhi4hf, fix_trunc_4si4hf, fix_trunc_4usi4hf, and 6 more.
Builtins or intrinsics referenced directly: __builtin_convertvector.
Attributes steering codegen or test shape: vector_size(64, vector_size(128, vector_size(256.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 0 `for` loops and 0 explicit `if` conditions after macro expansion.
The hot path is a single elementwise loop whose comparison or arithmetic expression is deliberately simple so the backend can select one unpacked SVE instruction family per lane width.

## Dependencies
Direct source/header dependencies: <stdint.h>.
Toolchain configuration is driven by DejaGnu options such as: -O2 -msve-vector-bits=2048 -fno-schedule-insns -fno-schedule-insns2.
DejaGnu execution mode markers: compile.
Conversion cases depend on `__builtin_convertvector` lowering into the right widening, narrowing, or truncating SVE instructions.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
These tests sit on the boundary between front-end vector syntax or builtins, tree vectorization, and AArch64 SVE backend pattern selection for unpacked lane shapes.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Unpacked-operation cases are sensitive to fast-math and trapping-math flags, so small optimizer changes can flip between direct SVE compares/arithmetic and more conservative expansion.

## Test/build signals
Declared DejaGnu mode: compile.
Key options: -O2 -msve-vector-bits=2048 -fno-schedule-insns -fno-schedule-insns2.
Build validation is primarily structural, using 1 function-body pattern check(s).
