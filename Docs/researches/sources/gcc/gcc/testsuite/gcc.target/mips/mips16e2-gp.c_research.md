# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16e2-gp.c

## Purpose
Check GP-relative loads, stores, and address formation in MIPS16e2 small-data mode.

## Important APIs/Data Structures
Defined entry points/helpers: `test01`, `test02`, `test03`, `test04`, `test05`, `test06`, `test07`, `test08`, ....
Global state or fixtures: `arr`, `c02`, `uc03`, `s04`, `s05`, `i06`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mno-abicalls -mgpopt -G8 -mabi=32 -mips16 -mmips16e2`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mno-abicalls -mgpopt -G8 -mabi=32 -mips16 -mmips16e2`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "-mno-abicalls -mgpopt -G8 -mabi=32 -mips16 -mmips16e2" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `test01:.*\taddiu\t\\\$2,\\\$28.*test01\n`, `test02:.*\tlb\t.*\\\$28.*test02\n`, `test03:.*\tlbu\t.*\\\$28.*test03\n`, `test04:.*\tlh\t.*\\\$28.*test04\n`, `test05:.*\tlhu\t.*\\\$28.*test05\n`, ....
