# Research: sources/gcc/gcc/config/i386/avx512vnniintrin.h

## Purpose
Defines the AVX-512 VNNI 512-bit integer dot-product intrinsics that GCC exposes through `<immintrin.h>`. The header is a thin frontend layer that maps Intel-style intrinsic names to GCC builtins.

## Important APIs/Data Structures
- `_mm512_dpbusd_epi32`, `_mm512_dpbusds_epi32`, `_mm512_dpwssd_epi32`, `_mm512_dpwssds_epi32`
- Masked and mask-zero forms using `__mmask16`
- `__m512i` / internal `__v16si` casts
- Feature gate: `#pragma GCC target("avx512vnni")`

## Control Flow
The file only contains inline wrappers. When `__AVX512VNNI__` is not already active, it pushes a temporary target option, emits wrappers, then restores options. Each wrapper casts user-visible vector types to GCC internal vector types and forwards directly to a matching `__builtin_ia32_*` implementation.

## Dependencies
Requires `_IMMINTRIN_H_INCLUDED`, AVX-512 vector types from included x86 intrinsic headers, and backend support for the VNNI builtins.

## Integration Points
Included transitively via `<immintrin.h>`. Frontend parsing and instruction selection must agree on the builtin names and mask widths. Codegen depends on the i386 backend recognizing the VNNI builtins.

## Risks
No runtime dispatch exists here; using these intrinsics without compiling for VNNI is a caller error. Mask parameters must match lane counts. Any builtin/backend mismatch breaks the public intrinsic API.

## Test/Build Signals
This header produces no objects by itself; validation is compile-time. Useful signals are successful compilation of VNNI intrinsics with and without surrounding target attributes, plus assembly checks for `vpdp*` instructions.
