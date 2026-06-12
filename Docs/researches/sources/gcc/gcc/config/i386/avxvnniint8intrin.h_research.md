# Research: sources/gcc/gcc/config/i386/avxvnniint8intrin.h

## Purpose
Provides AVX-VNNI-INT8 intrinsics for 128-bit and 256-bit integer dot products over packed bytes, again covering signed, mixed-sign, unsigned, and saturating variants.

## Important APIs/Data Structures
- `_mm_dpbssd_epi32`, `_mm_dpbsuds_epi32`, `_mm_dpbuuds_epi32`
- `_mm256_dpbssd_epi32`, `_mm256_dpbsud_epi32`, `_mm256_dpbuud_epi32`
- `__m128i`, `__m256i`
- Builtins like `__builtin_ia32_vpdpbssd128` and `__builtin_ia32_vpdpbuuds256`

## Control Flow
The file enables `avxvnniint8` if required, then maps each public intrinsic directly to one backend builtin. Every intrinsic consumes an accumulator plus two source vectors and returns a packed 32-bit accumulator vector.

## Dependencies
Requires `<immintrin.h>` and backend support for the AVX-VNNI-INT8 builtin set.

## Integration Points
This header is used by byte-oriented dot-product kernels, especially inference code. It is the INT8 companion to the INT16 VNNI header and fits the same width-polymorphic pattern.

## Risks
The naming is dense and semantically significant; swapping one letter changes signedness or saturation behavior. Since there are no masked forms, callers wanting predication must build it elsewhere.

## Test/Build Signals
Compile coverage should include all six operations at both widths. Assembly checks should show VNNI-INT8 instructions instead of hand-expanded multiply-add sequences.
