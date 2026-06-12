# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips64-dsp-ldx.c

## Purpose
Check that indexed 64-bit loads on MIPS64 DSP targets use `ldx` when expressed as ordinary array indexing.

## Important APIs/Data Structures
Defined entry points/helpers: `test`.

## Control Flow
Each function is a minimal wrapper around one source-level operation. The file relies on the backend to pick the intended instruction sequence, and the dg-final scans are the real acceptance criteria.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mgp64 -mdsp`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mgp64 -mdsp`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mgp64 -mdsp" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tldx\t`.
