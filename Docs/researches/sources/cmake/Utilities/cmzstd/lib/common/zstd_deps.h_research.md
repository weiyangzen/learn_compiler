# Research: sources/cmake/Utilities/cmzstd/lib/common/zstd_deps.h

## Purpose
This header centralizes libc and platform dependencies behind zstd-specific macros so the library can be retargeted to nonstandard environments. Its design goal is replaceability: consumers can swap this file or predefine its guards to build zstd with custom memory, math, assertion, I/O, or integer support.

## Important APIs/Data Structures
- Core memory macros:
  - `ZSTD_memcpy(d,s,l)`
  - `ZSTD_memmove(d,s,l)`
  - `ZSTD_memset(p,v,l)`
- Optional allocation macros when `ZSTD_DEPS_NEED_MALLOC` is set:
  - `ZSTD_malloc(s)`
  - `ZSTD_calloc(n,s)`
  - `ZSTD_free(p)`
- Optional 64-bit division macro when `ZSTD_DEPS_NEED_MATH64` is set:
  - `ZSTD_div64(dividend, divisor)`
- Optional facilities gated by feature macros:
  - `assert()` via `ZSTD_DEPS_NEED_ASSERT`
  - `ZSTD_DEBUG_PRINT(...)` via `ZSTD_DEPS_NEED_IO`
  - `intptr_t` via `ZSTD_DEPS_NEED_STDINT`

There are no structs or functions; the file is a dependency contract implemented with preprocessor guards.

## Control Flow
Control flow is entirely compile-time:
- It conditionally defines `_GNU_SOURCE` early on Linux-like platforms because combined builds may need GNU APIs such as `qsort_r`.
- It selects builtin memory intrinsics for GCC 4+ and falls back to standard libc functions otherwise.
- It conditionally includes `stdlib.h`, `assert.h`, `stdio.h`, or `stdint.h` only when the surrounding translation unit declares the corresponding need macro.

## Dependencies
- Standard headers: `limits.h`, `stddef.h`, `string.h`, and optional `stdlib.h`, `assert.h`, `stdio.h`, `stdint.h`.
- Compiler feature detection through predefined macros like `__GNUC__`, `__linux__`, and Android/Windows/Cygwin checks.

## Integration Points
This header underpins nearly every file in the subset:
- `zstd_internal.h` and `huf_compress.c` use the memory helpers.
- `fse_compress.c` asks for both malloc and 64-bit math support before including it.
- `hist.h` includes it just to obtain `size_t`.

Because the macros are the abstraction boundary, portability changes here propagate widely across compression and common layers.

## Risks
- Macro substitution means semantic changes can silently affect many files at once.
- The `_GNU_SOURCE` timing comment indicates combined-build sensitivity; including standard headers before this file in a monolithic build could change feature availability.
- Custom replacements must preserve alignment, overlap, and size semantics expected by callers such as `ZSTD_copy16()` and histogram movement.
- `ZSTD_div64` assumes native 64-bit division support unless overridden.

## Test/Build Signals
- Build success across libc and non-libc targets is the primary signal for this file.
- Warnings around missing declarations or feature macros would usually indicate incorrect include ordering or missing `ZSTD_DEPS_NEED_*` flags.
- Performance-sensitive builds depend on the builtin memory intrinsic path being selected where expected.
