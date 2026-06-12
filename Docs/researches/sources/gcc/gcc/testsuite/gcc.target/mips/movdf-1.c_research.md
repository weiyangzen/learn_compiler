# Research: sources/gcc/gcc/testsuite/gcc.target/mips/movdf-1.c

## Purpose
Check that DFmode argument/return moves go through memory on O32 FPXX ISA level 2 without high-half transfer instructions.

## Important APIs/Data Structures
Defined entry points/helpers: `foo`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mabi=32 -mfpxx isa=2`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mabi=32 -mfpxx isa=2`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "-mabi=32 -mfpxx isa=2" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `mthc1`, `mtc1`, `ldc1`.
