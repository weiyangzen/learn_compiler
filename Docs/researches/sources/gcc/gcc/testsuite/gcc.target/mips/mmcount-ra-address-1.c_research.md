# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mmcount-ra-address-1.c

## Purpose
Check the profiling prologue generated for a simple leaf function when `-mmcount-ra-address` is enabled.

## Important APIs/Data Structures
Defined entry points/helpers: `bazl`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-pg -mmcount-ra-address -mabi=64`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-pg -mmcount-ra-address -mabi=64`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-pg -mmcount-ra-address -mabi=64" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmove\t\\\$12,\\\$0`.
