# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-msubf.c

## Purpose
Check that simple subtraction/multiply idioms are fused into `msubf.s` and `msubf.d` when fast-math permits reassociation.

## Important APIs/Data Structures
Defined entry points/helpers: `test01`, `test02`, `test03`, `test04`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mhard-float -ffast-math -march=mips32r6`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mhard-float -ffast-math -march=mips32r6`.

## Risks
- Math-mode flags are part of the contract; different NaN/finite-math assumptions would legitimately change folding and instruction selection.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mhard-float -ffast-math -march=mips32r6" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmsubf\\.s\t`, `\tmsubf\\.d\t`.
