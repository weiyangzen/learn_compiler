# Research: sources/gcc/gcc/config/i386/avx512fp16intrin.h

## Purpose

This header exposes GCC's Intel-compatible AVX512-FP16 intrinsic API for x86 targets through `<immintrin.h>`. It provides the `_Float16` vector types and thousands of inline wrappers/macros that map C/C++ calls such as `_mm_add_sh`, `_mm256_load_ph`, `_mm512_fmadd_ph`, and conversion helpers onto GCC x86 builtins for AVX512-FP16 code generation. The file is both a user-facing API surface and an adapter layer that normalizes masking, rounding, scalar-lane semantics, and vector widths across 128-bit, 256-bit, and 512-bit half-precision operations.

## Important APIs and Data Structures

- Feature gating and inclusion discipline:
  - The file refuses direct inclusion unless `_IMMINTRIN_H_INCLUDED` is already defined.
  - If `__AVX512FP16__` is not enabled, it temporarily applies `#pragma GCC target("avx512fp16")` and later restores options with `#pragma GCC pop_options`.
- Core types:
  - Internal implementation vectors `__v8hf` and `__v16hf` model 8-lane and 16-lane `_Float16` storage.
  - Public aliasing-friendly types `__m128h`, `__m256h`, and their unaligned forms `__m128h_u`, `__m256h_u` are defined with `__may_alias__`.
  - The remainder of the file also relies on wider `__m512h`, integer vectors, and mask types such as `__mmask8`, `__mmask16`, and `__mmask32`, supplied by the surrounding intrinsic headers.
- Constructor and memory APIs:
  - `_mm_set_ph`, `_mm256_set_ph`, reverse-order variants, splat helpers, zero constructors, undefined constructors, scalar-load/store helpers, aligned and unaligned load/store entry points.
  - Similar constructor and memory patterns recur later for 512-bit vectors and complex half-precision helper aliases.
- Scalar half APIs (`*sh` families):
  - Arithmetic, min/max, compare, ordered/unordered compare, sqrt/rsqrt/rcp, scale/reduce/roundscale, fpclass, getexp/getmant, movement, and many conversion routines.
  - Fused multiply-add/subtract families and complex multiply/add helpers are wrapped with masked, maskz, and round-control variants.
- Packed half APIs (`*ph` families):
  - Vector arithmetic and comparison families for packed half lanes across 128/256/512-bit widths.
  - Rich conversion families bridge half precision with signed/unsigned integers of multiple widths and single/double-precision floating point.
  - Horizontal reduction helpers, permutation, blending, and alias macros for alternative Intel spellings are provided near the tail.
- Wrapper implementation style:
  - Many simple helpers are direct C vector operations or pointer casts.
  - Most semantic operations forward to GCC builtins such as `__builtin_ia32_addsh_mask`, `__builtin_ia32_cmpsh_mask_round`, `__builtin_ia32_getmantph512_mask_round`, or related width-specific forms.
  - Under `__OPTIMIZE__`, functions are emitted as `extern __inline`; otherwise constant-immediate-sensitive operations often become macros so literal immediate arguments can flow to the builtin correctly.

## Control Flow

The file is organized as a large sequence of API sections, each covering one instruction family. Control flow is declarative rather than algorithmic:

- Entry setup:
  - Header guards enforce inclusion ordering and feature enablement.
  - Optional target push/pop wraps the whole definition set when the translation unit itself lacks `__AVX512FP16__`.
- Type and primitive helper section:
  - Early definitions establish half-vector storage types and foundational constructors/load/store helpers.
- Repeating intrinsic section pattern:
  - A comment introduces one instruction family.
  - Unmasked wrappers usually call a builtin with all-ones mask and zero/merge defaults.
  - `_mask_` variants accept a passthrough vector and mask.
  - `_maskz_` variants substitute a zero vector instead of a passthrough vector.
  - `_round_` variants add an explicit rounding control parameter, commonly defaulting to `_MM_FROUND_CUR_DIRECTION` when not provided.
  - `__OPTIMIZE__` branches choose inline functions versus macros for immediates and constant-folding friendliness.
- Exit:
  - Alias macros collapse alternate Intel names onto canonical implementations.
  - The temporary AVX512-FP16 target state is popped if the header enabled it locally.

For scalar `*sh` operations specifically, most helpers preserve upper lanes from an input vector while operating on lane 0 only. Packed `*ph` operations apply the same mask/rounding conventions lane-wise across the full vector width.

## Dependencies

- Direct dependency on `<immintrin.h>` inclusion context and the surrounding GCC x86 intrinsic type ecosystem.
- Relies on GCC-specific language and backend features:
  - `_Float16`
  - vector attributes such as `__vector_size__`, `__aligned__`, and `__may_alias__`
  - GNU inline attributes
  - `#pragma GCC target` and option stack pragmas
  - a large set of x86 backend builtins in the `__builtin_ia32_*` namespace
- Depends on mask, vector, and rounding/control constants defined in sibling intrinsic headers, including predicates like `_CMP_EQ_OS` and rounding selectors like `_MM_FROUND_CUR_DIRECTION`.
- Uses other intrinsic helpers defined elsewhere in the x86 header stack, for example zero constructors or wider vector constructors referenced by later wrappers.

## Integration Points

- Front-end integration:
  - User code includes `<immintrin.h>` and receives these APIs transitively.
  - GCC front-end parsing must accept `_Float16`, vector attribute types, and constant-immediate builtin arguments.
- Middle/back-end integration:
  - Wrapper functions lower almost entirely through `__builtin_ia32_*` builtins, so semantic correctness depends on GCC's x86 builtin definitions and AVX512-FP16 instruction selection.
  - Masked and rounding variants encode Intel intrinsic calling conventions in a form the backend can map to EVEX-encoded instructions.
- Cross-header integration:
  - Uses the same naming, mask semantics, and type conventions as other x86 intrinsic headers, allowing mixed use with SSE/AVX/AVX512 APIs.
  - Conversion helpers bridge to `__m128`, `__m128d`, integer vectors, and scalar integer types, making this header an interoperability layer between half precision and other SIMD domains.
- ABI/user-code integration:
  - Aliasing-enabled vector typedefs and raw pointer casts support Intel-style load/store usage, including unaligned access through `_u` types.

## Risks

- Immediate-operand sensitivity:
  - Many compare, rounding, classification, and mantissa/exponent helpers require constant immediates. The split between inline functions and macros under `__OPTIMIZE__` suggests compile-time constant handling is a compatibility concern.
- Type and aliasing subtleties:
  - The API intentionally allows aggressive aliasing through `__may_alias__` and raw pointer casts. This matches intrinsic conventions but increases reliance on GCC's aliasing model and correct alignment assumptions.
- Scalar-lane semantics:
  - `*sh` wrappers typically update only element 0 and preserve or merge other lanes from an input operand. Misunderstanding which operand contributes upper lanes can cause silent numerical or dataflow bugs.
- Mask width inconsistencies:
  - Most scalar half operations use `__mmask8`, but some declarations such as the reciprocal helpers use `__mmask32` in scalar wrappers. That may be intentional due to shared builtin signatures, but it is a review hotspot because it is easy to misuse or misread.
- Backend coupling:
  - Nearly every nontrivial operation depends on a specific builtin name and operand ordering. Any mismatch between header wrapper conventions and backend builtin definitions would surface as wrong-code or intrinsic ABI breakage.
- Portability:
  - This is GCC/x86-specific infrastructure, not a portable half-precision SIMD abstraction. Code written directly against these APIs is tightly bound to AVX512-FP16 capable targets and GCC-compatible intrinsic semantics.

## Test/Build Signals

- Build-time signals in the file itself:
  - Direct inclusion is rejected at preprocessing time.
  - The entire header can self-enable `avx512fp16` for inline wrappers via pragma push/pop, which reduces the need for callers to compile the whole translation unit with that target but still ties successful compilation to GCC support for the feature.
  - The prevalence of builtin wrappers, immediate-sensitive macros, and cross-type conversions indicates this file is primarily validated through compiler tests that check parsing, overload shape, constant-immediate acceptance, and instruction lowering.
- Likely validation targets implied by the API surface:
  - Compile-only tests for every family (`*sh`, `*ph`, conversion, FMA, classification, permutation).
  - Codegen tests ensuring the expected AVX512-FP16 instructions are emitted for masked/unmasked/rounding forms.
  - Negative tests for direct inclusion and unsupported-target behavior.
  - Regression tests for scalar lane preservation, mask passthrough semantics, and conversion edge cases.
- Practical build signal for this repository subset:
  - The file is a header-only intrinsic definition layer; substantive confidence comes from successful GCC bootstrap/tests or focused x86 intrinsic tests rather than standalone execution within this subset.
