# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec_reve_2.c

## Purpose
Tests PowerPC code generation for `vec_reve`. Primary operation(s): `vec_reve`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_reve`. Defined functions: `vector int foo1(vector int a)`, `vector float foo2(vector float a)`, `vector short foo3(vector short a)`, `vector char foo4(vector char a)`. Important data structures/constants: vector type(s) `char a`, `char foo4`, `float a`, `float foo2`, `int a`, `int foo1`, `short a`, `short foo3`.

## Control Flow
Execution is organized around `foo1`, `foo2`, `foo3`, `foo4`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 4 explicit `return` statements to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power9 -mvsx -O2"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The main risk is drift between the intended PowerPC lowering and what this source treats as the unique correct code shape or runtime behavior.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-mdejagnu-cpu=power9 -mvsx -O2"`. Target gating: `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler-times {\mxxbrq\M} 4 } }`; `{ dg-final { scan-assembler-times {\mxxbrw\M} 2 } }`; `{ dg-final { scan-assembler-times {\mxxbrh\M} 1 } }`.
