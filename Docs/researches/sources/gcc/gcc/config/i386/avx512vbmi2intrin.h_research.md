# Research: sources/gcc/gcc/config/i386/avx512vbmi2intrin.h

## Purpose
This header exposes 512-bit AVX-512 VBMI2 intrinsics in GCC. Its surface groups into byte/word compress-expand operations and cross-lane double-shift operations with both immediate and per-lane variable counts.

## Important APIs and Data Structures
- Core types are `__m512i`, `__mmask64`, `__mmask32`, `__mmask16`, and `__mmask8`, depending on lane width.
- Compress/expand families cover `_mm512_mask{,z}_compress_epi8`, `_mm512_mask{,z}_compress_epi16`, `compressstoreu`, `_mm512_mask{,z}_expand_epi8`, `_mm512_mask{,z}_expand_epi16`, and masked expand-load helpers.
- Double-shift families cover `_mm512_shrdi_*`, `_mm512_shldi_*`, `_mm512_shrdv_*`, and `_mm512_shldv_*` over 16-bit, 32-bit, and 64-bit element widths, again with merge-mask and zero-mask forms.
- Builtin carrier types are `__v64qi`, `__v32hi`, `__v16si`, and `__v8di`.

## Control Flow
- The header requires inclusion through `<immintrin.h>` and pushes `#pragma GCC target("avx512vbmi2")` when `__AVX512VBMI2__` is absent.
- Immediate-count shift intrinsics are split on `__OPTIMIZE__`: optimized builds get inline functions, while non-optimized builds use macros that directly expand into builtins. This is likely to preserve immediate handling and avoid missed constant folding.
- Variable-count shift and compress/expand APIs stay as inline wrappers around `__builtin_ia32_*` calls.
- Masked forms consistently pass either the merge source or an explicit zero vector into the builtin mask operand.

## Dependencies
- Depends on GCC x86 backend builtins for `compress`, `expand`, `vpshrd`, `vpshld`, `vpshrdv`, and `vpshldv` instruction families.
- Depends on `<immintrin.h>` for type definitions and helper zero-vector intrinsics such as `_mm512_setzero_si512()`.
- Requires `__AVX512VBMI2__` support or acceptance of the temporary target pragma.

## Integration Points
- This header is the frontend contract that maps Intel-style VBMI2 intrinsic names onto GCC backend builtins.
- It integrates with vectorized byte/bit packing code, codecs, and data rearrangement kernels that need compress/expand semantics or cross-register bit shifts.
- The file also anchors the VL companion header, which mirrors most of these families at 128-bit and 256-bit widths.

## Risks
- The `__OPTIMIZE__` split means debug and release builds do not use exactly the same source-level implementation form, which can affect diagnostics and macro side effects.
- Immediate-count macros rely on callers supplying valid immediates; invalid constants are caught only through builtin diagnostics.
- Mask widths vary by lane size, so accidental reuse of the wrong mask type is an easy consumer error.
- Because the file is a thin shim, backend builtin regressions surface here with little isolation.

## Test/Build Signals
- Direct inclusion fails by design.
- Presence or absence of `__AVX512VBMI2__` determines whether the header emits a target push/pop block.
- The `__OPTIMIZE__` conditional is a clear build-time signal: both optimized and non-optimized compilation should be covered to exercise the macro and inline branches.
- Successful assembly lowering of compress/expand and shift families is the main verification path; the header contains no standalone algorithm to unit test.
