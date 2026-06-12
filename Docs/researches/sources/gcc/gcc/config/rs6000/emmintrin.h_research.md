# Research: sources/gcc/gcc/config/rs6000/emmintrin.h

## Purpose
This large header implements an SSE2 compatibility layer on PowerPC, primarily for `powerpc64le`, translating Intel `emmintrin.h` APIs onto AltiVec/VSX vector operations and scalar glue code.

## Important APIs/Data Structures
- Inclusion is intentionally blocked unless the user defines `NO_WARN_X86_INTRINSICS`, forcing readers to acknowledge the compatibility caveats.
- The header includes `<altivec.h>`, `<assert.h>`, and `<xmmintrin.h>`, then defines vector aliases such as `__v2df`, `__v2di`, `__v4si`, and user-visible types `__m128i`, `__m128d`, plus unaligned forms.
- It exports a very large inline API surface covering construction, loads/stores, arithmetic, comparisons, shuffles, logical operations, conversions, and integer SIMD operations corresponding to SSE2.
- Alignment-sensitive entry points such as `_mm_load_pd` and `_mm_store_pd` enforce 16-byte alignment with `assert`.
- Implementations rely heavily on AltiVec/VSX builtins like `vec_ld`, `vec_st`, `vec_vsx_ld`, `vec_xxpermdi`, splats, comparisons, and type punning via alias-friendly vector types.

## Control Flow
Most functions are straight-line wrappers, but there are a few recurring patterns. Construction and shuffle functions build vectors with explicit lane ordering to match x86 semantics; load/store functions choose aligned versus unaligned paths; scalar-double helpers carefully place scalar values in the correct lane because Power and x86 use different conventions for scalar values inside vector registers. The file's top-level control is compile-time: the warning/error gate and the inclusion of prerequisite SSE headers.

## Dependencies
- Power vector support through AltiVec/VSX and the RS/6000 backend's builtin lowering.
- `<xmmintrin.h>` and related x86 compatibility headers for shared types and helper APIs.
- Runtime alignment assumptions in the aligned load/store APIs.

## Integration Points
This is a user-facing installed header under GCC's x86-on-Power compatibility stack. It sits above lower-level AltiVec/VSX builtins and below portable user code that was originally written for SSE2.

## Risks
- The header explicitly documents semantic mismatches between XMM scalar-double layout and Power VSX/FPR conventions; apparently similar intrinsics may require extra shuffles and may not match x86 performance expectations.
- The enormous inline surface area makes maintenance drift likely, especially when Intel semantics or underlying Power builtins evolve.
- Alignment assertions catch only debug/assert-enabled misuse; release builds may still rely on caller discipline.

## Test/Build Signals
Signals include successful gated inclusion when users opt in, correct compilation of common SSE2 idioms on Power, alignment-sensitive tests for load/store paths, and semantic regression tests comparing numeric and lane-order behavior against expected SSE2-compatible results.
