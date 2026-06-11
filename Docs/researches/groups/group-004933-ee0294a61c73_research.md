## `sources/llvm-project/clang/lib/Headers/emmintrin.h`
- Purpose: Clang’s SSE2 intrinsic header layer for x86/x86_64. It exposes `__m128d`/`__m128i` operations as inline C/C++ APIs mapped to vector ops and `__builtin_ia32_*` builtins.
- Important symbols/configuration: hard architecture guard (`__i386__` or `__x86_64__` only); includes `xmmintrin.h`; defines aligned and unaligned vector types (`__m128d`, `__m128d_u`, `__m128i_u`); function attributes force `target("sse2")`, `always_inline`, and minimum vector width 128. Some `_Float16`/`__bf16` vector typedefs are only exposed under `__SSE2__`.
- Implementation pattern: simple arithmetic/logical intrinsics often compile to vector expressions or element mutation (`__a[0] += __b[0]`), while instruction-specific behavior uses builtins like `__builtin_ia32_minsd`, `__builtin_ia32_cmpeqpd`, `__builtin_ia32_cvttpd2dq`. Shuffle/extract helpers rely heavily on `__builtin_shufflevector`.
- Dependencies/integration role: this header is part of Clang’s intrinsic ABI surface. It depends on compiler-recognized vector typedefs and builtins, not library code. It also exposes declarations for runtime instruction wrappers such as `_mm_clflush`, `_mm_lfence`, `_mm_mfence`, and `_mm_pause`.
- ABI/reliability details: aligned loads/stores (`_mm_load_pd`, `_mm_store_pd`, `_mm_load_si128`, `_mm_store_si128`) use raw pointer casts and require 16-byte alignment; unaligned variants use packed `__may_alias__` wrapper structs. Scalar FP intrinsics generally preserve upper lanes by mutating lane 0 and returning the original vector.
- Risks/study notes: immediate-based macros like `_mm_shuffle_epi32`, `_mm_extract_epi16`, `_mm_cmp_pd`, `_mm_slli_si128` depend on compile-time immediates; NaN semantics differ across compare families and are documented inline; some interfaces are x86_64-only (`_mm_cvtsi64_sd`, `_mm_cvtsd_si64`, `_mm_stream_si64`); denormals-zero helpers only manipulate CSR bits and assume `_mm_getcsr`/`_mm_setcsr` are available from included headers.

## `sources/llvm-project/clang/lib/Headers/endian.h`
- Purpose: portable fallback `endian.h` for Clang when the platform does not provide one via `#include_next`.
- Important symbols/configuration: defines `LITTLE_ENDIAN`, `BIG_ENDIAN`, `PDP_ENDIAN`, `BYTE_ORDER`, plus compatibility aliases `__BYTE_ORDER`, `__LITTLE_ENDIAN`, `__BIG_ENDIAN`, `__PDP_ENDIAN`.
- Implementation pattern: conversion macros (`htobe16`, `htole32`, `be64toh`, etc.) are compile-time-selected from `__BYTE_ORDER__`; they either cast directly or apply `__builtin_bswap16/32/64`.
- Dependencies/integration role: uses `<stdint.h>` fixed-width types and compiler byte-order macros. `__CLANG_ENDIAN_CAST` abstracts C vs C++ cast syntax so the same macro bodies work in both languages.
- Risks: behavior changes completely if a system `endian.h` exists, so this is a fallback compatibility layer rather than a guaranteed implementation; only little- and big-endian are supported, with `#error` for anything else.
- Study notes: each macro evaluates its argument once in the visible definition; PDP endianness is named for compatibility but no host/network conversion family is implemented for it.

## `sources/llvm-project/clang/lib/Headers/enqcmdintrin.h`
- Purpose: exposes Intel `ENQCMD`/`ENQCMDS` enqueue-store intrinsics.
- Important symbols/configuration: direct inclusion is forbidden unless `__IMMINTRIN_H` is already active; `_DEFAULT_FN_ATTRS` enables `target("enqcmd")`.
- Implementation pattern: `_enqcmd(void *__dst, const void *__src)` and `_enqcmds(...)` are thin wrappers over `__builtin_ia32_enqcmd` / `__builtin_ia32_enqcmds`.
- Dependencies/integration role: compiler builtin bridge only; no software emulation or validation is present here.
- Risks: header comments specify 64-byte command records and distinct user vs privileged mode usage, but the API accepts raw `void *` and does not enforce size, alignment, privilege, or CPU feature checks.
- Study notes: return convention is inverted from many APIs: `0` means enqueue succeeded, `1` means failure.

## `sources/llvm-project/clang/lib/Headers/f16cintrin.h`
- Purpose: exposes F16C half-precision conversion intrinsics for scalar, 128-bit, and 256-bit forms.
- Important symbols/configuration: requires inclusion through `immintrin.h`; defines `__DEFAULT_FN_ATTRS128/256` with `target("f16c")` and min vector width 128/256; C++11+ versions are `constexpr`.
- Implementation pattern: float-to-half conversions are macro wrappers around `__builtin_ia32_vcvtps2ph` / `__builtin_ia32_vcvtps2ph256`; half-to-float uses `__builtin_bit_cast(__fp16, ...)` for scalar and `__builtin_convertvector` for vector forms.
- Dependencies/integration role: relies on Clang builtin support for `__fp16`, vector shuffles, and F16C codegen. The note explicitly says Clang keeps the 128-bit forms here instead of `emmintrin.h` because it does not emulate them with a library call.
- Risks: rounding-control operands are macro immediates, so callers must treat `imm` as instruction-encoding data; `_mm_cvtph_ps` only consumes the lower 64 bits of the input `__m128i`; `_mm256_cvtph_ps` consumes all 8 packed halves from a 128-bit input.
- Study notes: this header mixes true instruction builtins with language-level conversions, so some semantics come from Clang’s type system rather than a one-to-one builtin wrapper.

## `sources/llvm-project/clang/lib/Headers/float.h`
- Purpose: dispatcher header for floating-point limit/infinity/NaN macros, with platform-specific fallbacks.
- Important symbols/configuration: gated by `__need_float_float` and `__need_infinity_nan`; C23 (`__STDC_VERSION__ >= 202311L`) or non-strict ANSI causes infinity/NaN support to be requested.
- Implementation pattern: on MVS, it includes `__float_header_macro.h` then defers to the next system `float.h`. Otherwise it may defer to the platform `float.h` on MinGW/MSVC/AIX hosted builds, then includes Clang internal pieces `__float_float.h` and optionally `__float_infinity_nan.h`.
- Dependencies/integration role: this is mostly an inclusion orchestrator for internal headers and system overrides, not a macro-definition body by itself.
- Risks: visible behavior depends heavily on target platform macros, hosted/freestanding mode, and `include_next` availability; repeated inclusion is intentionally stateful through the `__need_*` sentinels.
- Study notes: the design separates “basic float constants” from “infinity/NaN extras”, which matters when other headers request only one subset.

## `sources/llvm-project/clang/lib/Headers/fma4intrin.h`
- Purpose: exposes AMD-style FMA4 intrinsics for 128-bit and 256-bit vectors.
- Important symbols/configuration: direct inclusion is blocked unless `__X86INTRIN_H` is active; includes `pmmintrin.h`; attributes target `fma4` with separate 128/256 min vector widths and optional `constexpr`.
- Implementation pattern: most operations use `__builtin_elementwise_fma` with sign changes on operands to express `macc`, `msub`, `nmacc`, `nmsub`; alternating add/sub variants use explicit builtins such as `__builtin_ia32_vfmaddsubps`.
- Dependencies/integration role: bridges Clang builtins to an older x86 ISA extension that is separate from standard FMA3 (`fma`).
- Risks: scalar helpers like `_mm_macc_ss`, `_mm_msub_sd`, etc. build results with `_mm_set_ss` / `_mm_set_sd`, which zero upper lanes rather than preserving them; that is a visible semantic difference from many scalar SSE/FMA wrappers in other headers.
- Study notes: FMA4 uses a distinct target feature and API surface even though many functions are expressible through generic fused-multiply-add builtins.

## `sources/llvm-project/clang/lib/Headers/fmaintrin.h`
- Purpose: exposes standard x86 FMA (`fma`, effectively FMA3-style) intrinsics for 128-bit and 256-bit float/double vectors and scalar low-lane forms.
- Important symbols/configuration: inclusion requires `__IMMINTRIN_H`; attributes target `"fma"` with 128/256 vector-width constraints and optional `constexpr`.
- Implementation pattern: ordinary add/sub/negated forms use `__builtin_elementwise_fma` plus operand sign manipulation; mixed add/sub lane patterns use `__builtin_ia32_vfmaddsubps/pd` and their 256-bit variants; scalar forms mutate `__A[0]` and return `__A`, preserving upper lanes.
- Dependencies/integration role: this is the front-end intrinsic façade for fused operations, hiding instruction encoding details like `213` operand order from user code.
- Risks: headers encode semantic formulas, not exact register-destination behavior; callers relying on non-fused rounding would get different results; mixed add/sub intrinsics depend on sign-flipping `__C`, so lane parity semantics matter.
- Study notes: contrast with `fma4intrin.h`: same mathematical family, but this header preserves upper lanes in scalar forms and is tied to `target("fma")`, not `target("fma4")`.

## `sources/llvm-project/clang/lib/Headers/fxsrintrin.h`
- Purpose: exposes FXSR state-save/restore intrinsics for x87/MMX/XMM/MXCSR register state.
- Important symbols/configuration: requires `immintrin.h`; `__DEFAULT_FN_ATTRS` targets `"fxsr"`; x86_64 adds `_fxsave64` and `_fxrstor64`.
- Implementation pattern: each intrinsic is a direct wrapper over one builtin: `__builtin_ia32_fxsave`, `fxrstor`, `fxsave64`, `fxrstor64`.
- Dependencies/integration role: low-level ABI/tooling hook for saving and restoring architectural FP/SIMD state to a caller-managed 512-byte memory image.
- Risks: the interface is intentionally untyped (`void *`), so the caller must provide a correctly sized, 16-byte-aligned buffer; restoring malformed or stale state is dangerous and unchecked by the header.
- Study notes: this header is about architectural state transfer, not arithmetic intrinsics, so it matters for context switching, debuggers, runtimes, and binary tooling rather than normal numeric code.
