# Research: sources/gcc/gcc/config/i386/avx10_2satcvtintrin.h

## Purpose
This header exposes GCC x86 intrinsic wrappers for the AVX10.2 saturating conversion subset. It maps Intel-style names onto GCC builtins for converting BF16, FP16, `float`, and `double` inputs into signed or unsigned integer vectors, mostly narrowed to 8-bit lanes and also to scalar 32-bit and 64-bit integer results. The file is a compatibility layer: it does not implement conversion logic itself, but standardizes signatures, masking behavior, and target gating for consumers that include `<immintrin.h>`.

## Important APIs/Data Structures
- API families are organized by source type and conversion semantics:
- `_mm*_ipcvts_*` wrappers perform saturating packed conversions.
- `_mm*_ipcvtts_*` wrappers perform truncating saturating packed conversions.
- `_mm*_cvtts_*` wrappers convert packed `ps`/`pd` values to integer vectors.
- `_mm*_cvtts_round*` and `_mm512_ipcvts_round*`/`_mm512_ipcvtts_round*` add explicit rounding-mode operands, with macro forms used where immediates must remain compile-time constants.
- Width variants are systematic across 128-, 256-, and 512-bit vector forms, with `mask` and `maskz` companions for nearly every operation.
- The header relies on vector and mask types defined earlier in the intrinsic stack, including `__m128i`, `__m256i`, `__m512i`, `__m128`, `__m256`, `__m512`, `__m128d`, `__m256d`, `__m512d`, `__m128bh`, `__m256bh`, `__m512bh`, `__m128h`, `__m256h`, `__m512h`, and mask types such as `__mmask8`, `__mmask16`, and `__mmask32`.
- Implementation is almost entirely direct forwarding to `__builtin_ia32_*` entry points such as `__builtin_ia32_cvtbf162ibs*`, `__builtin_ia32_cvttbf162iubs*`, `__builtin_ia32_cvtph2ibs*`, `__builtin_ia32_cvtps2iubs*`, `__builtin_ia32_cvttpd2dqs*`, and the corresponding `_round` forms.

## Control Flow
The file follows a repeated wrapper template rather than complex logic. A top-level include guard rejects direct inclusion unless `_IMMINTRIN_H_INCLUDED` is already set, then a target guard temporarily enables `avx10.2` with `#pragma GCC push_options` and `#pragma GCC target("avx10.2")` when the translation unit is not already compiled with `__AVX10_2__`. Each intrinsic then:
1. Casts the public vector type to the builtin’s expected internal vector type.
2. Supplies either an undefined passthrough vector, an explicit passthrough input, or a zero vector depending on whether the form is plain, `mask`, or `maskz`.
3. Invokes the matching builtin.
4. Casts the builtin result back to the public intrinsic type.

The later rounding APIs add an extra `const int __R` argument and switch to macros in some cases so the rounding control value remains an immediate operand acceptable to instruction selection.

## Dependencies
- Must be included indirectly through `<immintrin.h>`.
- Depends on GCC x86 builtin support for AVX10.2 conversion instructions.
- Depends on earlier intrinsic headers for vector types, undefined-value helpers, zero-value helpers, and masking helper intrinsics.
- Uses GCC-specific inline attributes and target pragmas rather than portable C constructs.

## Integration Points
This header fits into GCC’s x86 intrinsic layer as a leaf API surface for AVX10.2 conversion instructions. User code calls these `_mm*` wrappers; the wrappers lower directly to GCC builtins; the backend then selects AVX10.2 instructions if the target is enabled. The file also integrates with the rest of the intrinsic stack by reusing shared helper intrinsics like `_mm_setzero_si128`, `_mm256_setzero_si256`, `_mm512_setzero_si512`, and undefined-value constructors for passthrough lanes.

## Risks
- The surface area is large and highly repetitive, so copy/paste mistakes in builtin names, vector casts, or mask widths would be hard to spot and would silently miscompile specific variants.
- Mask widths differ by operation width and result width; mixing `__mmask8`, `__mmask16`, and `__mmask32` incorrectly would corrupt lane enable semantics.
- Many round-control variants depend on macro definitions to preserve immediate operands. Refactoring them into plain inline functions could break pattern matching in the backend.
- The API contracts assume consumers already understand the distinction between saturating conversion and truncating saturating conversion (`ipcvts` vs `ipcvtts`), which is easy to misuse.

## Test/Build Signals
- Build gating is explicit: direct inclusion triggers an error, and missing `__AVX10_2__` causes a temporary `#pragma GCC target("avx10.2")`.
- The file ends by popping target options when it enabled them locally, which indicates it is intended to be safely included in mixed-feature translation units.
- The 2.9k-line size and systematic naming imply that regression tests should cover representative combinations of source type, signedness, width, and masked/rounded variants rather than only a single happy path.
- Successful compilation is tied to backend support for the specific `__builtin_ia32_*` names; missing backend wiring would surface as compile-time builtin or instruction-selection failures.
