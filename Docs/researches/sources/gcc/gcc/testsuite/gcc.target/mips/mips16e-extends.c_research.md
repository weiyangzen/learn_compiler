# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16e-extends.c

## Purpose
Check that MIPS16e extend/truncate operations use the dedicated sign/zero-extension instructions.

## Important APIs/Data Structures
Defined entry points/helpers: `cksum16`, `cksum8`.
External integration symbols: `validate`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `(-mips16) isa_rev>=1 -mlong32`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(-mips16) isa_rev>=1 -mlong32`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "(-mips16) isa_rev>=1 -mlong32" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tzeh\t`, `\tseh\t`, `\tzeb\t`, `\tseb\t`.
