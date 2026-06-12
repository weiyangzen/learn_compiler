# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsu/vec-cmpne-4.c

## Purpose
Tests PowerPC code generation for `vec_cmpne`. Primary operation(s): `vec_cmpne`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_cmpne`. Defined functions: `vector bool short fetch_data(vector unsigned short *arg1_p, vector unsigned short *arg2_p)`. Important data structures/constants: vector type(s) `bool short
fetch_data`, `unsigned short`, `unsigned short arg_1`, `unsigned short arg_2`.

## Control Flow
Execution is organized around `fetch_data`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power9 -mvsx -O1"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Backend integration is validated with assembler scans for patterns such as `vcmpneh`.

## Risks
Assembler-pattern checks are brittle when the backend learns an equivalent mnemonic or instruction sequence that is still semantically correct.

## Test/Build Signals
Execution mode: `dg-do compile { target { powerpc*-*-* } }`. Compiler options: `dg-options "-mdejagnu-cpu=power9 -mvsx -O1"`. Target gating: `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler "vcmpneh" } }`.
