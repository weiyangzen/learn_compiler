# Research: sources/cmake/Utilities/cmzstd/lib/common/zstd_common.c

## Purpose
This file is a thin public-facing adapter layer for basic zstd library metadata and error handling. It exposes stable exported entry points for version reporting and translates generic internal error helpers from `error_private.h` into the public `ZSTD_*` API surface.

## Important APIs/Data Structures
- `unsigned ZSTD_versionNumber(void)`: returns the compile-time `ZSTD_VERSION_NUMBER`.
- `const char* ZSTD_versionString(void)`: returns the compile-time `ZSTD_VERSION_STRING`.
- `unsigned ZSTD_isError(size_t code)`: exported wrapper around `ERR_isError()`.
- `const char* ZSTD_getErrorName(size_t code)`: exported wrapper around `ERR_getErrorName()`.
- `ZSTD_ErrorCode ZSTD_getErrorCode(size_t code)`: converts a `size_t` status into the public enum.
- `const char* ZSTD_getErrorString(ZSTD_ErrorCode code)`: maps the enum form back to a string.

The only notable type here is `ZSTD_ErrorCode`, which comes from the public zstd headers included indirectly through `zstd_internal.h`.

## Control Flow
There is no branching-heavy logic. Each function immediately returns a constant or forwards to a matching helper in the internal error subsystem. `ZSTD_isError` is explicitly undefined before redefinition because `zstd_internal.h` maps it as an inline/internal macro, while this file must also provide a real exported symbol for callers outside the library.

## Dependencies
- `error_private.h`: owns the canonical error classification and string conversion routines.
- `zstd_internal.h`: brings in public/internal zstd declarations and version macros.
- `zstd_deps.h` indirectly participates because `ZSTD_DEPS_NEED_MALLOC` is defined before the internal include set, although this source does not call allocation routines itself.

## Integration Points
This file sits at the public ABI edge. Any caller using the bundled zstd library for version or error introspection reaches these symbols. Other compression files in this subset return `size_t` status codes expected to be interpreted through these wrappers.

## Risks
- ABI drift would be visible immediately because these are public symbols with no internal fallback.
- Because the implementation is only wrappers, any behavioral mismatch must come from `error_private.h` or inconsistent macro definitions in included headers.
- The explicit `#undef ZSTD_isError` is necessary; removing it would likely replace the exported function with a macro and break linkage expectations.

## Test/Build Signals
- Successful compilation proves the macro/export split between `zstd_internal.h` and this `.c` file is coherent.
- Link-time visibility of `ZSTD_versionNumber`, `ZSTD_isError`, and related functions is the main signal this file is wired correctly.
- Runtime smoke tests would be simple: compare version APIs against expected constants and verify that known `ERROR(...)` return values are recognized and named consistently.
