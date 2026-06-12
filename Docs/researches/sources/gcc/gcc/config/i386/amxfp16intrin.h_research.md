# Research: sources/gcc/gcc/config/i386/amxfp16intrin.h

## Purpose
This header provides the AMX-FP16 dot-product intrinsic wrapper for GCC. It exposes `_tile_dpfp16ps`, which maps to the `tdpfp16ps` instruction.

## Important APIs/data structures
The exposed API is `_tile_dpfp16ps(dst, src1, src2)`, implemented by `_tile_dpfp16ps_internal` with inline assembly. Definitions are limited to `__x86_64__`.

## Control flow
The header only checks for inclusion through `<immintrin.h>`, defines the macro on x86_64, and contains a trailing cleanup block for `__DISABLE_AMX_FP16__`. Unlike the other AMX headers in this set, it does not itself push a target option or define `__DISABLE_AMX_FP16__`.

## Dependencies
It depends on the immintrin umbrella and on assembler/compiler support for the `tdpfp16ps` mnemonic. It also implicitly depends on some outer include path or future edit to manage the missing AMX-FP16 pragma state.

## Integration points
The header participates in GCC’s AMX intrinsic family through `<immintrin.h>` and emits its instruction directly with inline assembly.

## Risks
This file stands out because its cleanup block references `__DISABLE_AMX_FP16__` without defining it locally and without a matching `#pragma GCC target("amx-fp16")` sequence. That asymmetry is a maintenance risk and could indicate either an intentional umbrella-level assumption or an incomplete implementation compared with the neighboring AMX headers.

## Test/build signals
The main signals are successful inclusion and assembly emission for `_tile_dpfp16ps`. A useful regression check is whether compilation works in translation units that do not already enable the AMX-FP16 feature, since this header does not currently add the target pragma itself.
