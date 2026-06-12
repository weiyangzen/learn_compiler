# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsu/vec-xlx-7.c

## Purpose
Tests PowerPC code generation for `__builtin_vec_vextulx`. Primary operation(s): `__builtin_vec_vextulx`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `__builtin_vec_vextulx`. Defined functions: `signed int fetch_data(unsigned int offset, vector signed int *datap)`. Important data structures/constants: vector type(s) `signed int`, `signed int data`.

## Control Flow
Execution is organized around `fetch_data`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<stddef.h>`, `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power8 -mvsx"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The main risk is drift between the intended PowerPC lowering and what this source treats as the unique correct code shape or runtime behavior.

## Test/Build Signals
Execution mode: `dg-do compile { target { powerpc*-*-* } }`. Compiler options: `dg-options "-mdejagnu-cpu=power8 -mvsx"`. Target gating: `dg-require-effective-target powerpc_vsx`.
