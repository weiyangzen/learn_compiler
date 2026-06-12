# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips32r2-mxhc1.c

## Purpose
Check that 64-bit FP/GPR transfers in O32+FP64 mode use `mthc1` and `mfhc1`.

## Important APIs/Data Structures
Defined entry points/helpers: `func1`, `func2`.

## Control Flow
Each function is a minimal wrapper around one source-level operation. The file relies on the backend to pick the intended instruction sequence, and the dg-final scans are the real acceptance criteria.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mabi=32 -mfp64`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mabi=32 -mfp64`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mabi=32 -mfp64" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmthc1\t`, `\tmfhc1\t`.
