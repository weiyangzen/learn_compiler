# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16e2-cache.c

## Purpose
Check code generation for the `cache` builtin in MIPS16e2 across several addressing forms.

## Important APIs/Data Structures
Target builtins: `__builtin_mips_cache`.
Defined entry points/helpers: `test01`, `test02`, `test03`, `test04`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mno-abicalls -mgpopt -G8 -mabi=32 -mips32r2 -mips16 -mmips16e2`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mno-abicalls -mgpopt -G8 -mabi=32 -mips32r2 -mips16 -mmips16e2`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "-mno-abicalls -mgpopt -G8 -mabi=32 -mips32r2 -mips16 -mmips16e2" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tcache\t0x14,0\\(\\\$4\\)`, `\tcache\t0x18,20\\(\\\$4\\)`, `\tcache\t(0x|)0,0\\(\\\$.\\)`, `\tcache\t0x4,-80\\(\\\$4\\)`.
