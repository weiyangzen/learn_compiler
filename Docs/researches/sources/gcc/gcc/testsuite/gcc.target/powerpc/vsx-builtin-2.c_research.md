# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-2.c

## Purpose
Tests PowerPC code generation for `__builtin_vsx_xvabssp`. Primary operation(s): `__builtin_vsx_xvabssp`, `__builtin_vsx_xvaddsp`, `__builtin_vsx_xvdivsp`, `__builtin_vsx_xvmaddsp`, `__builtin_vsx_xvmaxsp`, `__builtin_vsx_xvminsp`, .... This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `__builtin_vsx_xvabssp`, `__builtin_vsx_xvaddsp`, `__builtin_vsx_xvdivsp`, `__builtin_vsx_xvmaddsp`, `__builtin_vsx_xvmaxsp`, `__builtin_vsx_xvminsp`, `__builtin_vsx_xvmsubsp`, `__builtin_vsx_xvmulsp`, `__builtin_vsx_xvnabssp`, `__builtin_vsx_xvnmaddsp`, `__builtin_vsx_xvnmsubsp`, `__builtin_vsx_xvresp`, .... Defined functions: `void use_builtins(__vector float *p, __vector float *q, __vector float *r, __vector float *s)`. Important data structures/constants: vector type(s) `float`.

## Control Flow
Execution is organized around `use_builtins`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions.

## Dependencies
Harness/target requirements: `dg-skip-if "" { powerpc*-*-darwin* }`; `dg-options "-O2 -mdejagnu-cpu=power7"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Backend integration is validated with assembler scans for patterns such as `xvaddsp`, `xvsubsp`, `xvmulsp`, `vmadd`, `xvmsub`, `xvnmadd`, `vnmsub`, `xvdivsp`, ....

## Risks
Assembler-pattern checks are brittle when the backend learns an equivalent mnemonic or instruction sequence that is still semantically correct.

## Test/Build Signals
Execution mode: `dg-do compile { target { powerpc*-*-* } }`. Compiler options: `dg-options "-O2 -mdejagnu-cpu=power7"`. Target gating: `dg-skip-if "" { powerpc*-*-darwin* }`; `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler "xvaddsp" } }`; `{ dg-final { scan-assembler "xvsubsp" } }`; `{ dg-final { scan-assembler "xvmulsp" } }`; `{ dg-final { scan-assembler "vmadd" } }`; `{ dg-final { scan-assembler "xvmsub" } }`; `{ dg-final { scan-assembler "xvnmadd" } }`; `{ dg-final { scan-assembler "vnmsub" } }`; `{ dg-final { scan-assembler "xvdivsp" } }`; `{ dg-final { scan-assembler "xvmaxsp" } }`; `{ dg-final { scan-assembler "xvminsp" } }`; ....
