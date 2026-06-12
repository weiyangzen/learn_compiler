# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-minamaxa.c

## Purpose
Verify that the MIPSr6 absolute min/max builtins lower to the dedicated `mina.*` and `maxa.*` instructions.

## Important APIs/Data Structures
Target builtins: `__builtin_mipsr6_min_a_s`, `__builtin_mipsr6_min_a_d`, `__builtin_mipsr6_max_a_s`, `__builtin_mipsr6_max_a_d`.
Defined entry points/helpers: `test01`, `test02`, `test03`, `test04`.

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
- Key assembly signal(s): `mina\\.s`, `mina\\.d`, `maxa\\.s`, `maxa\\.d`.
