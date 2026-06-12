# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsu/vec-all-nez-7.c

## Purpose
Tests PowerPC code generation for `__builtin_vec_vcmpnez_p`. Primary operation(s): `__builtin_vec_vcmpnez_p`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `__builtin_vec_vcmpnez_p`. Defined functions: `int test_all_not_equal_and_not_zero(vector unsigned short *arg1_p, vector unsigned short *arg2_p)`. Important data structures/constants: vector type(s) `unsigned short`, `unsigned short arg_1`, `unsigned short arg_2`.

## Control Flow
Execution is organized around `test_all_not_equal_and_not_zero`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power8 -mvsx"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test.

## Risks
The main risk is drift between the intended PowerPC lowering and what this source treats as the unique correct code shape or runtime behavior.

## Test/Build Signals
Execution mode: `dg-do compile { target { powerpc*-*-* } }`. Compiler options: `dg-options "-mdejagnu-cpu=power8 -mvsx"`. Target gating: `dg-require-effective-target powerpc_vsx`.
