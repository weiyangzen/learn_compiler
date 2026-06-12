# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vector_float.c

## Purpose
Exercises a PowerPC-specific GCC testsuite case. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Defined functions: `vector float test(float *a, float *b, float *c, float *d)`. Important data structures/constants: vector type(s) `float`, `float
test`.

## Control Flow
Execution is organized around `test`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Harness/target requirements: `dg-options "-O2 -mdejagnu-cpu=power9 -mvsx"`; `dg-require-effective-target powerpc_vsx`; `dg-require-effective-target lp64`. The file mainly depends on the DejaGnu harness and the compiler options embedded in the test directives.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The main risk is drift between the intended PowerPC lowering and what this source treats as the unique correct code shape or runtime behavior.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-O2 -mdejagnu-cpu=power9 -mvsx"`. Target gating: `dg-require-effective-target powerpc_vsx`; `dg-require-effective-target lp64`. Postconditions: `{ dg-final { scan-assembler-not {\mlxssp} } }`; `{ dg-final { scan-assembler-not {\mlfs} } }`; `{ dg-final { scan-assembler-times {\mlwz\M} 4 } }`; `{ dg-final { scan-assembler-times {\mrldimi\M} 2 } }`; `{ dg-final { scan-assembler-times {\mmtvsrdd\M} 1 } }`.
