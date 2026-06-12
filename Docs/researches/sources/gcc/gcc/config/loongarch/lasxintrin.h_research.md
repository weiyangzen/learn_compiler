# Research: sources/gcc/gcc/config/loongarch/lasxintrin.h

## Purpose

This header exposes GCC's LASX intrinsic interface for LoongArch Advanced SIMD eXtension code generation. It gives C/C++ front ends a user-facing API layer over `__builtin_lasx_*` target builtins, mapping 256-bit vector operations, memory operations, comparisons, arithmetic, permutations, and lane/width conversion helpers into inline functions and immediate-form macros.

The file is primarily an ABI and frontend contract rather than an algorithmic implementation. Its job is to present stable names, type casts, and feature gates so source code can request LASX instructions without spelling compiler builtins directly.

## Important APIs and Data Structures

- Includes [`lsxintrin.h`](../../../../../../../../sources/gcc/gcc/config/loongarch/lsxintrin.h), which supplies the 128-bit LSX types used by the conversion section near the end of the file.
- Declares 256-bit vector typedefs for signed, unsigned, integer, and floating-point lanes:
  - `v32i8`, `v32u8`
  - `v16i16`, `v16u16`
  - `v8i32`, `v8u32`
  - `v4i64`, `v4u64`
  - `v8f32`, `v4f64`
- Declares alignment-relaxed companion types such as `v32i8_b`, `v16i16_h`, `v8i32_w`, and `v4i64_d`, which preserve vector width while changing alignment expectations.
- Defines public intrinsic carrier types:
  - `__m256` for 8-lane float vectors
  - `__m256i` for 256-bit integer vectors
  - `__m256d` for 4-lane double vectors
- Provides two major API shapes:
  - `extern __inline` wrappers for builtins that take register operands or return nontrivial types.
  - `#define __lasx_*` macros for immediate-operand forms where the constant constraint must remain visible to the compiler.
- Representative API families present in the file:
  - Shift/bit operations such as `__lasx_xvsll_*`, `__lasx_xvsra_*`, `__lasx_xvbitclr_*`
  - Arithmetic and saturation such as `__lasx_xvadd_*`, `__lasx_xvsubi_*`, `__lasx_xvsat_*`
  - Floating-point math and comparisons such as `__lasx_xvfmadd_*`, `__lasx_xvfcmp_*`
  - Memory and lane access such as `__lasx_xvld`, `__lasx_xvst`, `__lasx_xvldx`, `__lasx_xvstelm_*`
  - Permute/replicate helpers such as `__lasx_xvpermi_*`, `__lasx_xvreplgr2vr_*`, `__lasx_xvrepli_*`
  - 128/256 conversion helpers gated by `__loongarch_asx_sx_conv`, including `__lasx_cast_128*`, `__lasx_concat_128*`, `__lasx_extract_128_*`, and `__lasx_insert_128_*`

The file is broad rather than deep: it contains 555 inline wrappers, 203 immediate macros, and 758 builtin references, which is consistent with a generated intrinsic surface rather than hand-authored logic.

## Control Flow

There is almost no runtime control flow. The structure is compile-time gated and mechanically repetitive:

1. Include guard `_GCC_LOONGSON_ASXINTRIN_H` prevents double inclusion.
2. `#if defined(__loongarch_asx)` enables the entire header only when LASX target support is active.
3. Base vector typedefs and public `__m256*` aliases are declared first.
4. The bulk of the file defines wrapper after wrapper. Each wrapper:
   - accepts a public vector type or scalar/immediate argument,
   - casts operands into the builtin's expected internal vector typedef,
   - calls exactly one `__builtin_lasx_*`,
   - casts the result back into `__m256`, `__m256d`, `__m256i`, or `void`.
5. Immediate-only instructions are surfaced as macros so immediate values are preserved as compile-time constants for builtin validation.
6. A nested `#if defined(__loongarch_frecipe)` block adds reciprocal estimate and reciprocal-square-root estimate interfaces only when that feature macro is available.
7. A later `#if defined (__loongarch_asx_sx_conv)` block adds mixed 128/256-bit conversion and extraction/insertion helpers that bridge LASX and LSX types.
8. Closing `#endif`s terminate the feature-specific subsections and the main LASX gate.

Because every operation is a direct builtin forwarding layer, correctness depends on type selection and macro gating more than on branch logic.

## Dependencies

- Direct header dependency: `lsxintrin.h`
- Compiler dependency: GCC LoongArch target builtins named `__builtin_lasx_*`
- Target feature macros:
  - `__loongarch_asx` for the main interface
  - `__loongarch_frecipe` for reciprocal estimate helpers
  - `__loongarch_asx_sx_conv` for 128/256 conversion helpers
- GCC-specific attributes and vector extensions:
  - `vector_size`
  - `aligned`
  - `__may_alias__`
  - `__gnu_inline__`
  - `__always_inline__`
  - `__artificial__`
- LSX-defined 128-bit public types used in the conversion subsection:
  - `__m128`
  - `__m128d`
  - `__m128i`

## Integration Points

- Front ends include this header to access LASX operations using portable intrinsic names instead of raw builtins.
- The LoongArch backend must provide the corresponding builtin definitions and instruction selection patterns; this header does not function independently of backend support.
- Rust is called out explicitly in the `__loongarch_asx_sx_conv` comment block: that section exists partly to provide builtin interfaces whose signatures are easier for the Rust frontend to analyze from instruction-format metadata.
- Because the file includes LSX types and conversion helpers, it forms a bridge between the 128-bit and 256-bit vector intrinsic ecosystems in the LoongArch port.
- Memory access macros such as `__lasx_xvld`, `__lasx_xvst`, `__lasx_xvldx`, and `__lasx_xvstx` integrate user code with backend addressing-mode constraints by preserving immediate vs register offset distinctions.

## Risks

- Immediate-form interfaces are macros, not functions. Callers can encounter confusing diagnostics or multiple-evaluation hazards if they pass expressions with side effects, though most uses should be constant literals.
- The API relies heavily on explicit vector casts and `__may_alias__`; misuse or backend/frontend disagreement on type expectations could produce subtle codegen or aliasing issues.
- Feature-gated sections mean consumers may compile successfully on one target configuration and fail on another if they assume all declared names are always present.
- The header is mechanically large. Regeneration errors or backend builtin renames would create widespread but repetitive breakage that may not be obvious until target-specific compilation.
- Load/store macros encode immediate width assumptions (`si12`, `si8`, `ui2`, `ui3`, and similar comments). Incorrect caller constants should fail during compilation, but the surface area for constraint mismatches is large.
- The conversion subsection depends on consistent LSX type definitions from `lsxintrin.h`; changes there could silently affect LASX bridge APIs.

## Test/Build Signals

- Successful inclusion requires a GCC configuration exposing `__loongarch_asx`; absent that macro, the public intrinsic declarations disappear entirely.
- Build success for translation units using this header is a meaningful signal that:
  - the LoongArch frontend predefined macros are set correctly,
  - the backend registered the referenced `__builtin_lasx_*` builtins,
  - the LSX header dependency resolves cleanly.
- The presence of explicit instruction-format and data-template comments suggests the file is generated or maintained in sync with backend instruction metadata; any generator drift would likely surface as target compile failures rather than runtime regressions.
- No self-tests or assertions live in this header. Validation is external and must come from compile-only intrinsic tests, backend codegen tests, or frontend include tests for the gated sections.
