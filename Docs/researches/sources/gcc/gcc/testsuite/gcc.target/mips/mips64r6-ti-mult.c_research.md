# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips64r6-ti-mult.c

## Purpose
Check that 64x64 to 128-bit multiplication on MIPS64R6 is expanded inline with hardware multiply instructions instead of a libcall.

## Important APIs/Data Structures
Type aliases: `unsigned __int128 u128`, `unsigned long long u64`.
Defined entry points/helpers: `test`.
Global state or fixtures: `u128`, `u64`.

## Control Flow
Each function is a minimal wrapper around one source-level operation. The file relies on the backend to pick the intended instruction sequence, and the dg-final scans are the real acceptance criteria.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mabi=64 -march=mips64r6`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mabi=64 -march=mips64r6`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mabi=64 -march=mips64r6" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `__multi3`, `dmul`, `dmuhu`.
