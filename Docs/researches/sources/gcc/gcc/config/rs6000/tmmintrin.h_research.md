# Research: sources/gcc/gcc/config/rs6000/tmmintrin.h

## Purpose
This header provides a PowerPC implementation of Intel SSSE3-style intrinsics for code being ported to AltiVec-enabled systems. It exposes the familiar `_mm_*` APIs while mapping them onto vector operations that GCC can compile for `rs6000`.

## Important APIs/Data Structures
- The header includes `<altivec.h>`, `<assert.h>`, and `<pmmintrin.h>`, so it extends the SSE emulation stack rather than standing alone.
- Exported inline APIs cover absolute value families (`_mm_abs_epi8/16/32`, `_mm_abs_pi8/16/32`), align-right operations (`_mm_alignr_epi8`, `_mm_alignr_pi8`), horizontal add/subtract operations, saturating horizontal arithmetic, byte shuffle operations, sign operations, multiply-add unsigned-by-signed byte pairs, and rounded high-word multiply operations.
- The data types are the SSE compatibility types inherited from earlier headers, chiefly `__m128i` and `__m64`.

## Control Flow
The header begins with a hard error unless `NO_WARN_X86_INTRINSICS` is defined, which forces callers to opt into the x86-on-PowerPC compatibility layer intentionally. After the include guard, nearly all logic is inline-function based. Several functions branch on `__LITTLE_ENDIAN__` to correct lane ordering, and the `_mm_sign_*` families are only exposed when `_ARCH_PWR8` is available. Counted operations such as `_mm_alignr_epi8` use explicit immediate-count handling plus endian-conditioned vector rearrangement.

## Dependencies
- Direct textual dependencies are `altivec.h`, `assert.h`, and `pmmintrin.h`.
- The implementation depends on prior SSE compatibility typedefs and helpers, which come from the include chain rather than this file.
- Architecture feature macros like `_ARCH_PWR8` and endianness macros like `__LITTLE_ENDIAN__` govern which implementations are compiled.

## Integration Points
- This file sits in GCC's x86 intrinsic compatibility stack for `rs6000`. User code normally reaches it through higher-level headers such as `tmmintrin.h` or aggregate x86 intrinsic headers.
- It integrates Intel-oriented application code with PowerPC vector code generation without changing the source-level API names.

## Risks
- Semantics depend on lane-order correction. Endian mistakes in helpers like `_mm_alignr_*` or `_mm_shuffle_*` would produce silent data corruption rather than obvious build failures.
- `_ARCH_PWR8`-gated APIs create portability cliffs inside the compatibility layer itself.
- The compatibility warning is disabled by macro, so downstream code can compile even when the PowerPC implementation is only an approximation of x86 expectations.

## Test/Build Signals
- Build success requires `NO_WARN_X86_INTRINSICS` and a working AltiVec-capable include environment.
- `_ARCH_PWR8` determines whether the sign families are available.
- Good verification signals are compile coverage across big-endian and little-endian builds plus execution tests for byte-lane-sensitive intrinsics such as `_mm_alignr_epi8` and `_mm_shuffle_epi8`.
