# Research: sources/gcc/gcc/config/i386/xopintrin.h

## Purpose
This header exposes GCC's public intrinsic wrappers for AMD's XOP extension set. It extends the x86 umbrella with vector integer multiply-accumulate, horizontal arithmetic, rotates/shifts, rich compare/predicate forms, floating-point fraction extraction, and permutation helpers.

## Important APIs/Data Structures
- Include contract: it errors unless pulled through `<x86intrin.h>` and also includes `<fma4intrin.h>`.
- Feature gating uses `target("xop")` and temporary `__DISABLE_XOP__`.
- The file exports about 120 inline wrappers and macros, grouped into clear families: integer MACC instructions, horizontal add/sub, `vpcmov`/`vpperm`, rotate and shift operations, signed/unsigned `pcom` predicates across element widths, `frcz` operations, and `permute2` helpers for 128/256-bit float and double vectors.
- It depends on public vector types such as `__m128i`, `__m256i`, `__m128`, `__m256`, `__m128d`, and `__m256d`.

## Control Flow
The header is purely compile-time and inline-wrapper driven. After validating inclusion and enabling the XOP target if needed, it emits a long sequence of one-to-one wrappers around `__builtin_ia32_*` functions. Immediate-sensitive forms again split between inline wrappers and macro fallbacks under `__OPTIMIZE__`.

## Dependencies
It depends on prior SIMD type declarations from the broader x86 intrinsic stack and on backend builtin support for XOP and FMA4 instructions. Because XOP is vendor-specific and obsolete on modern CPUs, the builtin mapping is the critical dependency.

## Integration Points
`x86intrin.h` exposes this header transitively. Front-end users call the public names, while the backend must preserve exact builtin signatures and feature strings so these wrappers continue to compile and lower correctly.

## Risks
Public-header compatibility is the main risk. The API surface is large, immediate forms are macro-sensitive, and XOP support is niche enough that regressions may go unnoticed. Any drift between wrapper names and builtin availability produces hard compile failures for users that still target XOP.

## Test/Build Signals
The best signals are compile-time: correct inclusion through `<x86intrin.h>`, successful lowering of `__builtin_ia32_*` calls, and stable code generation for both optimized inline-immediate paths and macro fallback paths. There is no local runtime validation in the file itself.
