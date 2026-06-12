# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsu/vec-xl-len-5.c

## Purpose
Tests PowerPC code generation for `vec_xl_len`. Primary operation(s): `vec_xl_len`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `vec_xl_len`. Defined functions: `__vector unsigned __int128 fetch_data(unsigned __int128 *address, size_t length)`. Important data structures/constants: vector type(s) `unsigned __int128
fetch_data`.

## Control Flow
Execution is organized around `fetch_data`. Control flow is mostly straight-line, with the function body serving as a thin wrapper around a single builtin or intrinsic call. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Headers: `<stddef.h>`, `<altivec.h>`. Harness/target requirements: `dg-options "-mdejagnu-cpu=power9 -mvsx"`; `dg-require-effective-target lp64`; `dg-require-effective-target powerpc_vsx`. The implementation depends on PowerPC vector builtin declarations from `<altivec.h>` and the backend lowering for the selected ISA level.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Backend integration is validated with assembler scans for patterns such as `sldi`, `lxvl`.

## Risks
`__int128` support is part of the contract here, so failures may reflect type lowering issues rather than only the named intrinsic. Assembler-pattern checks are brittle when the backend learns an equivalent mnemonic or instruction sequence that is still semantically correct. Address-plus-length builtins are vulnerable to off-by-one, alignment, and lane-pack interpretation mistakes.

## Test/Build Signals
Execution mode: `dg-do compile { target { powerpc*-*-* } }`. Compiler options: `dg-options "-mdejagnu-cpu=power9 -mvsx"`. Target gating: `dg-require-effective-target lp64`; `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-assembler "sldi" } }`; `{ dg-final { scan-assembler "lxvl" } }`.
