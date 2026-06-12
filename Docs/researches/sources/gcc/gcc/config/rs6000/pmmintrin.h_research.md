# Research: sources/gcc/gcc/config/rs6000/pmmintrin.h

## Purpose
This header implements Intel SSE3 intrinsics on PowerPC using VMX/VSX operations. It is part of GCC's x86 SIMD source-compatibility layer for Power targets.

## Important APIs/data structures
- Includes `<emmintrin.h>` and builds on the SSE/SSE2 compatibility type system.
- Exported inlines include:
  - arithmetic variants `_mm_addsub_ps`, `_mm_addsub_pd`,
  - horizontal ops `_mm_hadd_ps`, `_mm_hsub_ps`, `_mm_hadd_pd`, `_mm_hsub_pd`,
  - duplication/load helpers `_mm_movehdup_ps`, `_mm_moveldup_ps`, `_mm_loaddup_pd`, `_mm_movedup_pd`,
  - unaligned load helper `_mm_lddqu_si128`.
- Uses vector constants and `vec_xor`, `vec_add`, `vec_sub`, `vec_perm`, `vec_mergeh`, `vec_mergel`, and `vec_vsx_ld`.

## Control flow
Like `mmintrin.h`, the file begins with a mandatory warning `#error` unless `NO_WARN_X86_INTRINSICS` is defined. Functional branching is limited:
- `_ARCH_PWR8` gates implementations that need POWER8 vector facilities (`_mm_movehdup_ps`, `_mm_moveldup_ps`).
- Most other functions directly build a result from one or two vector expressions.
There is no dynamic dispatch; selection happens at compile time through macros.

## Dependencies
- Depends on SSE compatibility types from `<emmintrin.h>`.
- Requires AltiVec/VSX builtins and Power vector types.
- Assumes GCC can lower `vec_perm` and related operations efficiently enough for source-compatibility use.

## Integration points
- Used by code ported from x86 that includes SSE3 headers on rs6000.
- Bridges x86 API names to Power vector primitives without backend-specific builtins in this file itself.

## Risks
- Horizontal operations are explicitly called out as poorer structural matches to Power; codegen quality is a real risk.
- `_mm_monitor` and `_mm_wait` are not implemented because PowerISA has no direct equivalent.
- POWER8-gated APIs create portability gaps across older Power chips.

## Test/build signals
- Build signals include `NO_WARN_X86_INTRINSICS`, `_ARCH_PWR8`, and successful inclusion of the SSE2 compatibility layer.
- Regression tests should cover lane ordering in horizontal ops, odd/even sign handling in `addsub`, and correct POWER8 gating for duplication helpers.
