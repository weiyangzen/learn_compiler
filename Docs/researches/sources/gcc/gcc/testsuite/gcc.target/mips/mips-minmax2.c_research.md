# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-minmax2.c

## Purpose
Check that calls to externally-declared `fmin`/`fmax` functions are recognized and lowered to MIPSr6 min/max instructions.

## Important APIs/Data Structures
Defined entry points/helpers: `test01`, `test02`, `test03`, `test04`.
External integration symbols: `fmin`, `fmax`, `fminf`, `fmaxf`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mhard-float -march=mips32r6`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mhard-float -march=mips32r6`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mhard-float -march=mips32r6" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmin\\.d\t`, `\tmin\\.s\t`, `\tmax\\.d\t`, `\tmax\\.s\t`.
