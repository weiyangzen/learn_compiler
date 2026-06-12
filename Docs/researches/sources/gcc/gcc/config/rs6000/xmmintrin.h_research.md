# Research: sources/gcc/gcc/config/rs6000/xmmintrin.h

## Purpose
This header provides a large PowerPC implementation of Intel SSE-style intrinsics. It lets source code written around `xmmintrin.h` and related x86 headers compile on `rs6000` by mapping familiar SSE APIs onto AltiVec and newer Power instruction sequences.

## Important APIs/Data Structures
- The header defines `__m128`, `__m128_u`, and `__v4sf`, and pulls in `<altivec.h>`, `<assert.h>`, `<mmintrin.h>`, and `<mm_malloc.h>`.
- API coverage includes load/store routines, scalar and packed arithmetic, reciprocal and reciprocal-square-root approximations, min/max, bitwise operations, comparisons, ordered/unordered compare predicates, scalar extraction and conversion, shuffles and unpacking, movemask operations, MMX-style helper routines, streaming stores, fences, pause, prefetch support, and the `_MM_TRANSPOSE4_PS` macro.
- Many functions are emitted as always-inline compatibility wrappers using the x86 naming scheme, for example `_mm_load_ps`, `_mm_add_ps`, `_mm_cmp*`, `_mm_movemask_ps`, `_mm_stream_ps`, `_mm_pause`, and `_mm_shuffle_ps`.

## Control Flow
The file starts with the same compatibility opt-in error gate used by the other x86 wrapper headers. It then conditionally undefines `vector`, `pixel`, and `bool` under strict ANSI modes before including support headers. Implementation control flow is almost entirely inline-function based. Many operations branch on `_ARCH_PWR7`, `_ARCH_PWR8`, `_ARCH_PWR10`, `__powerpc64__`, `__LITTLE_ENDIAN__`, or `__BIG_ENDIAN__` to select instruction sequences and lane-order adjustments. Scalar operations preserve upper lanes manually, while helpers like movemask, conversion, shuffle, and MMX compatibility paths contain architecture- and endian-specific rearrangement logic.

## Dependencies
- Direct textual dependencies are `altivec.h`, `assert.h`, `mmintrin.h`, and `mm_malloc.h`.
- The implementation relies on Power-specific architecture feature macros and vector builtins exposed through those headers.
- Memory allocation helpers `_mm_malloc` and `_mm_free` come from the included allocation header rather than local definitions.

## Integration Points
- This file is the main body of the rs6000 x86 intrinsic emulation stack. Higher-level aggregate headers can include it and expose a broad SSE surface to ported code.
- It integrates with Power ISA feature progression by using newer implementation paths when `_ARCH_PWR7`, `_ARCH_PWR8`, or `_ARCH_PWR10` are available.
- The header also links MMX compatibility behavior to SSE-style vector definitions by depending on `mmintrin.h`.

## Risks
- Semantic fidelity is the main risk. Many x86 intrinsics have subtle edge cases around NaNs, lane order, exceptions, alignment, or streaming behavior, and this header reinterprets them on a different architecture.
- Endian correction appears throughout the file. Regressions in a single byte-order path can produce correct builds with incorrect runtime data.
- Architecture gating means the visible or optimal implementation changes across Power generations, which raises compatibility and performance drift risk.

## Test/Build Signals
- Builds require explicit `NO_WARN_X86_INTRINSICS` opt-in and a PowerPC vector-capable environment.
- Architecture-specific code paths should be compiled in multiple configurations so `_ARCH_PWR7`, `_ARCH_PWR8`, and `_ARCH_PWR10` branches are exercised.
- The strongest validation signals are execution tests for compare, conversion, shuffle, movemask, and MMX-bridge routines because those are the most lane-order-sensitive parts of the header.
