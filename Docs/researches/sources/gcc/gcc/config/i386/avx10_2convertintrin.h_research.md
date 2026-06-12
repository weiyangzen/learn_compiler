# Research: sources/gcc/gcc/config/i386/avx10_2convertintrin.h

## Purpose

`avx10_2convertintrin.h` provides AVX10.2 conversion intrinsics for half-precision, BF8, and HF8 formats. Its role is to expose a public x86 intrinsic API for packed format conversion, including conversions from pairs of FP32 vectors to FP16 vectors, conversions between packed FP16 vectors and 8-bit floating formats, and bias-assisted conversion variants that pair integer bias inputs with packed half data. The header is almost entirely a veneer over GCC builtins, with one notable synthesized path for BF8-to-FP16 expansion.

## Important APIs/Data Structures

The main vector types are `__m128h`, `__m256h`, and `__m512h` for packed half-precision values, plus `__m128i`, `__m256i`, and `__m512i` for packed 8-bit payload storage and bias inputs. Key API groups are `_mm*_cvtx2ps_ph` and `_mm512_*cvtx_round2ps_ph` for converting two FP32 vectors into a packed FP16 result; `_mm*_cvtbiasph_bf8`, `_mm*_cvts_biasph_bf8`, `_mm*_cvtbiasph_hf8`, and `_mm*_cvts_biasph_hf8` for bias-assisted packing from half data into BF8/HF8 encodings; `_mm*_cvt2ph_bf8`, `_mm*_cvts_2ph_bf8`, `_mm*_cvt2ph_hf8`, and `_mm*_cvts_2ph_hf8` for packing two half vectors into byte-form floating formats; `_mm*_cvthf8_ph`, `_mm*_cvtph_bf8`, `_mm*_cvtph_hf8`, `_mm*_cvts_ph_bf8`, and `_mm*_cvts_ph_hf8` for direct half-byte conversions; and `_mm*_cvtbf8_ph` for expanding BF8 payloads back into FP16 vectors.

A notable structure choice is that several conversions change width asymmetrically. For example, 256-bit or 512-bit sources may return narrower integer vectors because the packed 8-bit destination contains fewer total bits than the half-precision source. The rounding-aware `_mm512_cvtx_round2ps_ph` family also exposes an explicit rounding immediate, while default `_mm512_cvtx2ps_ph` uses `_MM_FROUND_CUR_DIRECTION`.

## Control Flow

The file follows the same high-level control flow as other AVX10.2 headers: reject direct inclusion, locally enable `target("avx10.2")` when necessary, define public wrappers, then restore the prior target state. Most wrappers directly forward to one builtin with four standard patterns: an all-ones mask for unmasked use, a merge operand for masked use, a zero vector for zero-masked use, and an explicit rounding argument for the 512-bit pairwise FP32-to-FP16 conversions.

The only substantial non-builtin logic is the BF8-to-FP16 family. `_mm*_cvtbf8_ph` and its masked variants are synthesized from existing integer expansion helpers such as `_mm*_cvtepi8_epi16`, left-shift helpers such as `_mm*_slli_epi16`, and cast helpers such as `_mm*_castsi*_ph`. That implementation indicates the BF8 decode path is representable as sign-extension plus exponent-bit placement rather than requiring a dedicated backend builtin.

Under `__OPTIMIZE__`, the explicit-rounding `_mm512_cvtx_round2ps_ph` family is emitted as inline functions; otherwise it falls back to macros so the rounding immediate stays visible to the builtin call.

## Dependencies

The header depends on `<immintrin.h>` for half-vector typedefs, integer vector typedefs, mask types, zero/undefined helpers, cast helpers, and conversion helpers such as `_mm*_cvtepi8_epi16`. Backend behavior depends on a large set of GCC i386 builtins for AVX10.2 conversions, including `__builtin_ia32_vcvt2ps2phx*`, `__builtin_ia32_vcvtbiasph2bf8*`, `__builtin_ia32_vcvthf82ph*`, `__builtin_ia32_vcvtph2bf8*`, and their masked variants.

## Integration Points

This header integrates user-facing intrinsic names with GCC’s x86 builtin namespace and with pre-existing integer and cast intrinsics from the broader x86 header stack. The BF8 decode functions are especially integrated with existing SIMD integer helpers rather than with new dedicated conversion builtins. The file also acts as a format boundary between public API types: FP32 inputs, FP16 vector results, and packed integer containers that represent BF8 or HF8 payloads. That makes it a glue layer between multiple encoding domains rather than a single-format header.

## Risks

The biggest risk is semantic opacity. Names like `cvtbias`, `cvts_bias`, `cvt2ph`, and `cvts_2ph` expose several closely related conversion modes whose exact rounding or bias semantics are not self-describing at the callsite. Width-changing return types also create room for misuse, because some wider source vectors intentionally return narrower packed-byte destinations. The BF8-to-FP16 path is another risk point because it is synthesized out of integer operations instead of using a dedicated builtin, so a misunderstanding of the intended bit layout would affect every `_cvtbf8_ph` variant. Finally, immediate rounding control appears only for the 512-bit `_cvtx_round2ps_ph` family, so callers must know which conversions allow explicit rounding and which always use current direction or builtin-specific defaults.

## Test/Build Signals

Important signals are compile-time feature gating through `<immintrin.h>` and AVX10.2 target enablement, plus build-mode coverage for the `__OPTIMIZE__` split in the explicit-rounding FP32-to-FP16 family. Tests should verify that mask widths follow destination lane counts, not source register width, especially for conversions that collapse into packed 8-bit containers. Because several functions return narrower integer vectors from wider half inputs, type-checking and ABI-level compile tests are important. The BF8 expansion path deserves dedicated coverage because it is assembled from existing intrinsics rather than a single builtin and therefore exercises cross-header integration in addition to backend lowering.
