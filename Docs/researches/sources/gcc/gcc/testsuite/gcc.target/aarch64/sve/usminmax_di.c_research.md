# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/usminmax_di.c

## Purpose
This file is a GCC testsuite `compile` case covering AArch64 min/max idiom recognition for signed and unsigned 64-bit lanes under `gcc.target/aarch64/sve`.

## Important APIs/data structures
Macro layer: MIN, MAX, FUNC.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 4 `for` loops and 0 explicit `if` conditions after macro expansion.

## Dependencies
Toolchain configuration is driven by DejaGnu options such as: -O2 --param aarch64-autovec-preference=asimd-only.
DejaGnu execution mode markers: compile.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
Although kept in the SVE target directory, the file also checks that AArch64 vector preference and idiom recognition select the right signed/unsigned min-max instructions.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.

## Test/build signals
Declared DejaGnu mode: compile.
Key options: -O2 --param aarch64-autovec-preference=asimd-only.
Build validation is primarily structural, using 8 assembler scan directive(s).
