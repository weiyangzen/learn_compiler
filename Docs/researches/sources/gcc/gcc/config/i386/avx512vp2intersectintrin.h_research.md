# Research: sources/gcc/gcc/config/i386/avx512vp2intersectintrin.h

## Purpose
Defines the AVX-512 VP2INTERSECT 512-bit intrinsics that compute intersection masks between two packed vectors and return the results through pointer outputs.

## Important APIs/Data Structures
- `_mm512_2intersect_epi32`
- `_mm512_2intersect_epi64`
- Output parameters `__mmask16 *` and `__mmask8 *`
- Builtins `__builtin_ia32_2intersectd512` and `__builtin_ia32_2intersectq512`

## Control Flow
If `__AVX512VP2INTERSECT__` is absent, the header temporarily enables it with `#pragma GCC target`. Each intrinsic is a void inline wrapper that forwards vector operands and mask output pointers to the backend builtin.

## Dependencies
Requires `<immintrin.h>`, `__m512i`, mask types, and backend lowering for the VP2INTERSECT builtins.

## Integration Points
Used by vector set-membership or join-style kernels that need mask outputs instead of packed arithmetic results. Integration depends on the caller providing valid writable mask pointers.

## Risks
The API writes through raw pointers, so null or aliased outputs are caller hazards. Since the intrinsic does not return a value, misuse is easier to hide in generic wrappers. There is also no software fallback in this header.

## Test/Build Signals
Compile tests should verify both element widths and correct pointer types. Assembly tests should confirm `vp2intersectd/q` emission under AVX-512 VP2INTERSECT.
