# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-class.c

## Purpose
Verify that the MIPSr6 floating-point class builtins lower directly to `class.s` and `class.d`.

## Important APIs/Data Structures
Target builtins: `__builtin_mipsr6_class_s`, `__builtin_mipsr6_class_d`.
Defined entry points/helpers: `test01`, `test02`.

## Control Flow
Each function is a minimal wrapper around one source-level operation. The file relies on the backend to pick the intended instruction sequence, and the dg-final scans are the real acceptance criteria.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mhard-float -march=mips32r6`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mhard-float -march=mips32r6`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mhard-float -march=mips32r6" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `class\\.s`, `class\\.d`.
