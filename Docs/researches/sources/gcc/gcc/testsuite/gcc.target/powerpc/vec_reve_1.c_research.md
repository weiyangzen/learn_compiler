# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec_reve_1.c

## Purpose
Tests PowerPC code generation for `vec_reve`. Primary operation(s): `vec_reve`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_reve`. Defined functions: `vector double foo1(vector double a)`, `vector long long foo2(vector long long a)`. Important data structures/constants: vector type(s) `double a`, `double foo1`, `long long a`, `long long foo2`.

## Control Flow
Execution is organized around `foo1`, `foo2`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 2 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-O2 -mvsx"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The main risk is drift between the intended PowerPC lowering and what this source treats as the unique correct code shape or runtime behavior.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-O2 -mvsx"`. Target gating: `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler-times {\mxxpermdi\M} 2 } }`.
