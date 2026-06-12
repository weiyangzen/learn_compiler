# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-ps-type-2.c

## Purpose
Check paired-single instruction selection from C vector operations in a GP32 configuration, including conditional moves materialized through control flow.

## Important APIs/Data Structures
Type aliases: `float v2sf __attribute__ ((vector_size(8)))`.
Defined entry points/helpers: `init`, `move`, `load`, `store`, `add`, `sub`, `neg`, `mul`, ....
Global state or fixtures: `A`.

## Control Flow
The file defines many tiny wrappers for vector construction, load/store, arithmetic, fused arithmetic, and conditional moves. The wrappers are intentionally independent so each target pattern can be scanned in isolation.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `(HAS_MADDPS) -mmadd4 -mgp32 -mpaired-single -ffinite-math-only forbid_cpu=octeon.* -mbranch-cost=2`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(HAS_MADDPS) -mmadd4 -mgp32 -mpaired-single -ffinite-math-only forbid_cpu=octeon.* -mbranch-cost=2`.

## Risks
- Math-mode flags are part of the contract; different NaN/finite-math assumptions would legitimately change folding and instruction selection.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "(HAS_MADDPS) -mmadd4 -mgp32 -mpaired-single -ffinite-math-only forbid_cpu=octeon.* -mbranch-cost=2" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tcvt.ps.s\t`, `\tmov.ps\t`, `\tldc1\t`, `\tsdc1\t`, `\tadd.ps\t`, ....
