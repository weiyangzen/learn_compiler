# Research: sources/gcc/gcc/config/i386/avxneconvertintrin.h

## Purpose
Implements the AVX-NE-CONVERT intrinsic surface for converting between compact BF16 or FP16 storage formats and wider FP32 vectors, including broadcast helpers and narrowing conversion back to BF16.

## Important APIs/Data Structures
- Broadcast intrinsics: `_mm_bcstnebf16_ps`, `_mm256_bcstnesh_ps`
- Expansion intrinsics: `_mm_cvtneebf16_ps`, `_mm256_cvtneeph_ps`, `_mm_cvtneobf16_ps`
- Narrowing intrinsics: `_mm_cvtneps_avx_pbh`, `_mm256_cvtneps_avx_pbh`
- Specialized types: `__bf16`, `_Float16`, `__m128bh`, `__m256bh`, `__m128h`, `__m256h`

## Control Flow
The file enables `avxneconvert` if needed, then provides inline wrappers that cast pointer or vector arguments to the internal builtin types and immediately forward them to `__builtin_ia32_*` implementations.

## Dependencies
Requires `<immintrin.h>`, BF16/FP16 vector type definitions from adjacent intrinsic headers, and backend builtin support for the AVX-NE-CONVERT instructions.

## Integration Points
This header connects user code performing mixed-precision tensor-style operations to GCC's x86 builtins. It also relies on the type ecosystem established by newer x86 floating-point intrinsic headers.

## Risks
The APIs depend on nonstandard scalar and vector element types, so type visibility and include ordering matter. The "even" versus "odd" conversion naming is easy to misuse. Pointer-based broadcast forms also rely on correctly typed and aligned source memory from the caller.

## Test/Build Signals
Compile tests should cover BF16 and FP16 paths separately, pointer broadcasts, and narrowing conversions. Assembly checks should confirm dedicated conversion instructions instead of scalar unpack/conversion sequences.
