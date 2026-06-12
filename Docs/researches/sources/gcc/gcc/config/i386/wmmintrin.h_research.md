# Research: sources/gcc/gcc/config/i386/wmmintrin.h

## Purpose
This header exposes GCC's 128-bit AES and carry-less multiplication intrinsics for x86. It is the classic crypto intrinsic layer that predates the wider VAES and VPCLMULQDQ headers.

## Important APIs/Data Structures
The AES APIs are `_mm_aesdec_si128`, `_mm_aesdeclast_si128`, `_mm_aesenc_si128`, `_mm_aesenclast_si128`, `_mm_aesimc_si128`, and `_mm_aeskeygenassist_si128`. The PCLMUL API is `_mm_clmulepi64_si128`. Most AES round operations are macros over `__builtin_ia32_aes*` builtins, while `_mm_aesimc_si128` is an inline function and the immediate-based helpers use inline-vs-macro split definitions under `__OPTIMIZE__`.

## Control Flow
The file includes `emmintrin.h` first for SSE2 definitions, then opens an AES feature block using `target("aes,sse2")`, defines the AES surface, restores options, and later opens a second feature block using `target("pclmul,sse2")` for carry-less multiplication. Immediate-operand helpers again choose inline wrappers in optimized builds and macro wrappers otherwise.

## Dependencies
Dependencies include `emmintrin.h`, GCC vector typedefs, backend AES and PCLMUL builtins, and the `aes`, `pclmul`, and `sse2` target features. This header forms the 128-bit base that later wide-vector crypto headers build around.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this file. Related headers `vaesintrin.h` and `vpclmulqdqintrin.h` extend the same conceptual API families to 256-bit and 512-bit vectors, so this file is the narrow-width anchor for x86 crypto intrinsics.

## Risks
Immediate-operand APIs such as `_mm_aeskeygenassist_si128` and `_mm_clmulepi64_si128` depend on correct constant handling across optimization modes. Because several entry points are macros rather than inline functions, debugging user diagnostics and preserving consistent semantics across include contexts can also be slightly harder.

## Test/Build Signals
The separate AES and PCLMUL target blocks are the main build signals. Validation should cover both feature domains independently, both optimization modes for immediate wrappers, and compatibility with the wider-vector companion headers.
