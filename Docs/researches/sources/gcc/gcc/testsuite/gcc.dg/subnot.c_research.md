# Research: sources/gcc/gcc/testsuite/gcc.dg/subnot.c

## Purpose
This file is a GCC testsuite case for `subnot.c` focused on bitwise simplification. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It preserves a narrow compiler behavior contract encoded directly in directives, declarations, and small focused probes. The visible callable surface centers on g. Compilation is shaped by options such as -O -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the file: g.

## Control flow
Control enters through g when the testcase needs executable code. Visible statement structure includes 1 `return`. Post-compile control is completed by scan directives such as ~.

## Dependencies
Compiler pipeline dependencies are selected with options such as -O -fdump-tree-optimized. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O -fdump-tree-optimized. `dg-final` appears 1 time(s) to gate targets or verify the final artifact. Dump streams or named pass outputs checked by the harness include optimized. Assembler or dump integration is expressed through scan patterns such as ~. The source path `sources/gcc/gcc/testsuite/gcc.dg/subnot.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 9 source lines, 190 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), artifact scan coverage, bitwise simplification.
