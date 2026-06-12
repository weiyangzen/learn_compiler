# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/volatile-mem.c

## Purpose
This tests if the instructions used for C atomic are optimised properly as atomic by the target code, too. Primary operation(s): `atomic_load_explicit`.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `atomic_load_explicit`. Defined functions: `int load(_Atomic int *ptr)`.

## Control Flow
Execution is organized around `load`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<stdatomic.h>`. Harness/target requirements: `dg-options "-O2 -std=c11"`; `dg-require-effective-target lp64`. The implementation depends on C11 atomics and on the rs6000 backend recognizing that the selected memory order can map to a minimal instruction sequence.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The main risk is drift between the intended PowerPC lowering and what this source treats as the unique correct code shape or runtime behavior.

## Test/Build Signals
Compiler options: `dg-options "-O2 -std=c11"`. Target gating: `dg-require-effective-target lp64`. Postconditions: `{ dg-final { scan-assembler-times {(?n)^\s+[a-z]} 2 } }`; `{ dg-final { scan-assembler-times {\mlwa\M} 1 } }`.
