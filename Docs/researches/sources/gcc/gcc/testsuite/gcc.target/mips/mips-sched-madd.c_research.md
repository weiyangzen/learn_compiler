# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-sched-madd.c

## Purpose
Check scheduler/code-generation behavior for multiply-accumulate chains when an unrelated multiply is also present.

## Important APIs/Data Structures
Defined entry points/helpers: `foo`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-march=24kf`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-march=24kf`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-march=24kf" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmult\t`, `\tmadd\t`.
