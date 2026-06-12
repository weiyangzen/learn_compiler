# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16-attributes-2.c

## Purpose
Check diagnostics for conflicting or incompatible `mips16`/`nomips16` function attributes.

## Important APIs/Data Structures
Defined entry points/helpers: `f1`, `f2`, `f3`, `f4`.

## Control Flow
There is no runtime path. The file alternates declarations and definitions with conflicting attributes so the compiler must reject the invalid combinations.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `(-mips16)`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(-mips16)`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "(-mips16)" ; dg-error "conflicting" ; dg-error "conflicting" ; dg-error "conflicting" ; ....
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Expected build result is diagnostic emission for invalid source patterns, not successful code generation.
