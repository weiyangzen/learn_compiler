# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mmcount-ra-address-3.c

## Purpose
Check the return-address pointer passed to profiling code for a function with a very large stack frame.

## Important APIs/Data Structures
Defined entry points/helpers: `bar`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-pg -mmcount-ra-address -mabi=64 -mno-abicalls`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-pg -mmcount-ra-address -mabi=64 -mno-abicalls`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-pg -mmcount-ra-address -mabi=64 -mno-abicalls" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tdla\t\\\$12,200008\\(\\\$sp\\)`.
