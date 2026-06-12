# Research: sources/gcc/gcc/config/rs6000/mmintrin.h

## Purpose
This header emulates Intel MMX intrinsics on PowerPC, primarily to ease source-porting from x86/x86_64 to powerpc64le. It maps the `__m64` API onto Power scalar and vector operations, often using AltiVec/VSX where profitable and falling back to scalar/union-based implementations.

## Important APIs/data structures
- `typedef ... unsigned long long __m64;` makes the MMX storage type a 64-bit scalar.
- `__m64_union` provides lane-wise reinterpretation into bytes, shorts, ints, floats, and a double.
- Exported inline APIs span:
  - conversion/setup: `_mm_cvtsi32_si64`, `_mm_cvtsi64_m64`, `_mm_set_pi*`, `_mm_set1_pi*`,
  - unpack/pack: `_mm_unpackhi_*`, `_mm_unpacklo_*`, `_mm_packs_*`,
  - arithmetic: `_mm_add_*`, `_mm_sub_*`, `_mm_adds_*`, `_mm_subs_*`, `_mm_madd_pi16`, `_mm_mul*`,
  - shifts/logical ops: `_mm_sll*`, `_mm_sra*`, `_mm_srl*`, `_mm_and_si64`, `_mm_or_si64`, `_mm_xor_si64`,
  - comparisons: `_mm_cmpeq_*`, `_mm_cmpgt_*`.
- Legacy `_m_*` aliases are retained for compatibility.

## Control flow
The file starts with a hard error unless `NO_WARN_X86_INTRINSICS` is defined, making the portability caveat explicit. Implementations then branch mainly on:
- `_ARCH_PWR8`: uses efficient vector register transfers and vector instructions for many operations.
- `__LITTLE_ENDIAN__`: swaps lane packing order where x86 and Power element ordering differ.
Simple operations are direct scalar expressions; more complex byte/short lane operations use `vec_*` intrinsics or `__m64_union` fallback code.

## Dependencies
- Includes `<altivec.h>`.
- Relies on GNU inline semantics, vector builtins such as `vec_packs`, `vec_mergel`, `vec_cmplt`, `vec_sel`, and endian macros.
- Assumes a 64-bit target model where `unsigned long long` is the natural carrier for `__m64`.

## Integration points
- User-facing compatibility layer for x86 MMX source code compiled on PowerPC.
- Sits below higher-level SSE compatibility headers that may reuse or extend the same types.
- Tightly coupled to backend vector lowering quality; many inline bodies expect GCC to optimize the chosen scalar/vector idioms well.

## Risks
- Semantics are source-compatible, not performance-equivalent. The header explicitly warns that some MMX idioms expand into long sequences or require POWER8 for efficient transfers.
- Endianness handling is subtle and can regress lane ordering.
- Because `__m64` is a scalar alias rather than a native 8-byte vector type, some code patterns may behave differently in optimization/debugging contexts.

## Test/build signals
- Build signals include `_ARCH_PWR8`, `__LITTLE_ENDIAN__`, and successful inclusion of `<altivec.h>`.
- Regression tests should focus on lane order, saturating arithmetic, shift edge cases, and parity between `_mm_*` and `_m_*` aliases.
- Performance-oriented tests matter for pack/unpack and byte/short arithmetic because those paths most depend on vector lowering quality.
