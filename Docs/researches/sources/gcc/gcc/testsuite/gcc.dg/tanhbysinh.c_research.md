# Research: sources/gcc/gcc/testsuite/gcc.dg/tanhbysinh.c

## Purpose
This file is a GCC testsuite case for `tanhbysinh.c` focused on directive-driven regression coverage. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It preserves a narrow compiler behavior contract encoded directly in directives, declarations, and small focused probes. The visible callable surface centers on sinhf, tanhf, sinh, tanh, sinhl, tanhl, __attribute__. Compilation is shaped by options such as -Ofast -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the file: sinhf, tanhf, sinh, tanh, sinhl, tanhl, __attribute__.
- `extern` contracts relied on by the testcase: sinhf, tanhf, sinh, tanh, sinhl, tanhl.

## Control flow
Control enters through sinhf, tanhf, sinh, tanh, sinhl, tanhl, __attribute__ when the testcase needs executable code. Visible statement structure includes 3 `return`. Post-compile control is completed by scan directives such as sinh, tanh, sinhf, tanhf, and 5 more.

## Dependencies
The testcase expects external definitions or ABI contracts for sinhf, tanhf, sinh, tanh, sinhl, tanhl. Compiler pipeline dependencies are selected with options such as -Ofast -fdump-tree-optimized. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -Ofast -fdump-tree-optimized. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. `dg-final` appears 9 time(s) to gate targets or verify the final artifact. Dump streams or named pass outputs checked by the harness include optimized. Assembler or dump integration is expressed through scan patterns such as sinh, tanh, sinhf, tanhf, and 5 more. The source path `sources/gcc/gcc/testsuite/gcc.dg/tanhbysinh.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 41 source lines, 1251 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 9 `dg-final` marker(s), artifact scan coverage, directive-driven regression coverage.
