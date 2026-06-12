# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-bclri.c

## Purpose
Check that an MSA vector AND with a one-bit-cleared immediate constant is optimized to `bclri.d`.

## Important APIs/Data Structures
Type aliases: `long long v2i64 __attribute__ ((vector_size(16)))`.
Defined entry points/helpers: `and_d_msa`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mno-mips16 -mfp64 -mhard-float -mmsa`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mno-mips16 -mfp64 -mhard-float -mmsa`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mno-mips16 -mfp64 -mhard-float -mmsa" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `bclri.d`.
