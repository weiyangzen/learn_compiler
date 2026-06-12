# Research: sources/gcc/gcc/config/i386/amxfp8intrin.h

## Purpose
This header exposes AMX-FP8 tile dot-product intrinsics for several operand encodings. It covers BF8/HF8 mixed and homogeneous matrix multiply-accumulate instruction forms.

## Important APIs/data structures
The main APIs are `_tile_dpbf8ps`, `_tile_dpbhf8ps`, `_tile_dphbf8ps`, and `_tile_dphf8ps`, each backed by a corresponding `_internal` inline-assembly macro. Definitions are restricted to `__x86_64__`.

## Control flow
After verifying inclusion through `<immintrin.h>`, the header defines the x86_64 macros and then conditionally pops `__DISABLE_AMX_FP8__` if some outer context defined it. Like `amxfp16intrin.h`, this file does not locally push target options.

## Dependencies
Dependencies include GCC-compatible inline assembly, the immintrin umbrella, x86_64 tile-register support, and assembler knowledge of the `tdp*8ps` AMX mnemonics.

## Integration points
It integrates with low-level AMX code via `<immintrin.h>` and uses direct instruction emission instead of builtins. It is part of the newer AMX family adjacent to BF16, FP16, TF32, and INT8 support.

## Risks
The same asymmetry seen in `amxfp16intrin.h` appears here: the file conditionally pops `__DISABLE_AMX_FP8__` without establishing that state locally. That makes feature-enablement behavior less self-contained than the other AMX headers and raises maintenance risk.

## Test/build signals
Build signals include successful x86_64 assembly of all four macros. A targeted check should confirm whether these intrinsics work when the translation unit is not already compiled with the AMX-FP8 feature enabled.
