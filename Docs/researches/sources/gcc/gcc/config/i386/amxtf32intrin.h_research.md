# Research: sources/gcc/gcc/config/i386/amxtf32intrin.h

## Purpose
This header provides the AMX-TF32 matrix multiply intrinsic for GCC. It exposes `_tile_mmultf32ps`, mapping directly to the `tmmultf32ps` instruction.

## Important APIs/data structures
The public macro is `_tile_mmultf32ps(src1_dst, src2, src3)`, implemented by `_tile_mmultf32ps_internal`. The file conditionally enables `amx-tf32` and restricts definitions to `__x86_64__`.

## Control flow
The header validates inclusion through `<immintrin.h>`, pushes the `amx-tf32` target feature if necessary, defines the x86_64 macro, and pops the option state afterward.

## Dependencies
Dependencies are the immintrin umbrella, GNU inline assembly, x86_64 AMX tile support, and assembler understanding of `tmmultf32ps`.

## Integration points
This file is one narrowly scoped member of the GCC AMX intrinsic family. It integrates into user code through `<immintrin.h>` and relies on inline assembly rather than a named builtin wrapper.

## Risks
The main risks are feature-gating correctness and assembler support for a relatively new mnemonic. Because the API directly names destination/source tile registers, misuse can be easy and diagnostics sparse.

## Test/build signals
Successful x86_64 compile/assemble with and without global `-mamx-tf32` is the main signal. Assembly inspection should confirm emission of `tmmultf32ps`.
