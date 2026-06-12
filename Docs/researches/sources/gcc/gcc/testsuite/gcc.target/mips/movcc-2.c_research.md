# Research: sources/gcc/gcc/testsuite/gcc.target/mips/movcc-2.c

## Purpose
Check long-valued selects and simple constant-valued selects for `movz`/`movn` generation.

## Important APIs/Data Structures
Defined entry points/helpers: `sub4`, `sub5`, `sub6`, `sub7`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `(HAS_MOVN)`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(HAS_MOVN)`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "(HAS_MOVN)" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmovz\t`, `\tmovn\t`.
