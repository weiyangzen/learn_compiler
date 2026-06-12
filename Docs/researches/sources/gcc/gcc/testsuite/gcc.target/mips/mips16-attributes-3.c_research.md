# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16-attributes-3.c

## Purpose
Check that both `mips16` and `nomips16` functions can be assigned to ordinary function pointers.

## Important APIs/Data Structures
The file is intentionally small; its main API surface is the single wrapper or test function it defines.

## Control Flow
There is no runtime path. Static initialization of plain function pointers is enough to prove the attribute-bearing symbols remain type-compatible at the language level.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `(-mips16)`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(-mips16)`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "(-mips16)" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
