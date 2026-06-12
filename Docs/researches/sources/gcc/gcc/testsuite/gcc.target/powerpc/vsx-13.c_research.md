# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-13.c

## Purpose
Variations of tests that require VSX support.  This is a variation of the altivec-13.c testcase. Primary operation(s): `vec_sld`, `vec_srl`, `vec_sro`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_sld`, `vec_srl`, `vec_sro`. Defined functions: `void foo(void)`. Important data structures/constants: vector type(s) `bool long long vubll1`, `double vd1`, `signed char vsc1`, `signed int long long vsill1`, `unsigned char vuc1`, `unsigned int long long vuill1`.

## Control Flow
Execution is organized around `foo`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions.

## Dependencies
Headers: `<altivec.h>`. Harness/target requirements: `dg-options "-mvsx"`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Backend integration is validated with assembler scans for patterns such as `vsldoi`, `vsr `, `vsro`.

## Risks
Assembler-pattern checks are brittle when the backend learns an equivalent mnemonic or instruction sequence that is still semantically correct.

## Test/Build Signals
Execution mode: `dg-do compile { target powerpc*-*-* }`. Compiler options: `dg-options "-mvsx"`. Target gating: `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler-times "vsldoi" 4 } }`; `{ dg-final { scan-assembler-times "vsr " 2 } }`; `{ dg-final { scan-assembler-times "vsro" 4 } }`.
