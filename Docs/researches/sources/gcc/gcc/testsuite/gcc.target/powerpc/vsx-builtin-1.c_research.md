# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-1.c

## Purpose
Tests PowerPC code generation for `__builtin_vsx_xvabsdp`. Primary operation(s): `__builtin_vsx_xvabsdp`, `__builtin_vsx_xvadddp`, `__builtin_vsx_xvdivdp`, `__builtin_vsx_xvmadddp`, `__builtin_vsx_xvmaxdp`, `__builtin_vsx_xvmindp`, .... This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `__builtin_vsx_xvabsdp`, `__builtin_vsx_xvadddp`, `__builtin_vsx_xvdivdp`, `__builtin_vsx_xvmadddp`, `__builtin_vsx_xvmaxdp`, `__builtin_vsx_xvmindp`, `__builtin_vsx_xvmsubdp`, `__builtin_vsx_xvmuldp`, `__builtin_vsx_xvnabsdp`, `__builtin_vsx_xvnmadddp`, `__builtin_vsx_xvnmsubdp`, `__builtin_vsx_xvredp`, .... Defined functions: `void use_builtins(__vector double *p, __vector double *q, __vector double *r, __vector double *s)`. Important data structures/constants: vector type(s) `double`.

## Control Flow
Execution is organized around `use_builtins`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions.

## Dependencies
Harness/target requirements: `dg-skip-if "" { powerpc*-*-darwin* }`; `dg-options "-O2 -mdejagnu-cpu=power7"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Backend integration is validated with assembler scans for patterns such as `xvadddp`, `xvsubdp`, `xvmuldp`, `xvmadd`, `xvmsub`, `xvnmadd`, `xvnmsub`, `xvdivdp`, ....

## Risks
Assembler-pattern checks are brittle when the backend learns an equivalent mnemonic or instruction sequence that is still semantically correct.

## Test/Build Signals
Execution mode: `dg-do compile { target { powerpc*-*-* } }`. Compiler options: `dg-options "-O2 -mdejagnu-cpu=power7"`. Target gating: `dg-skip-if "" { powerpc*-*-darwin* }`; `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler "xvadddp" } }`; `{ dg-final { scan-assembler "xvsubdp" } }`; `{ dg-final { scan-assembler "xvmuldp" } }`; `{ dg-final { scan-assembler "xvmadd" } }`; `{ dg-final { scan-assembler "xvmsub" } }`; `{ dg-final { scan-assembler "xvnmadd" } }`; `{ dg-final { scan-assembler "xvnmsub" } }`; `{ dg-final { scan-assembler "xvdivdp" } }`; `{ dg-final { scan-assembler "xvmaxdp" } }`; `{ dg-final { scan-assembler "xvmindp" } }`; ....
