# Research: sources/cmake/Utilities/cmzstd/lib/common/zstd_trace.h

## Purpose
This header defines zstd’s optional tracing hook ABI. It allows an external integrator to observe the start and end of compression or decompression operations without hard-linking the core library to a tracing implementation.

## Important APIs/Data Structures
- Feature-selection macros:
  - `ZSTD_HAVE_WEAK_SYMBOLS`
  - `ZSTD_WEAK_ATTR`
  - `ZSTD_TRACE`
- Data structures:
  - `ZSTD_Trace`: versioned payload containing streaming flag, dictionary metadata, compressed/uncompressed sizes, and either compression params or active context pointers.
  - `ZSTD_TraceCtx`: opaque nonzero token returned by begin hooks and fed back to end hooks.
- Weak hook declarations:
  - `ZSTD_trace_compress_begin()`
  - `ZSTD_trace_compress_end()`
  - `ZSTD_trace_decompress_begin()`
  - `ZSTD_trace_decompress_end()`

## Control Flow
The control flow is compile-time and integration-driven:
- Weak symbol support is enabled only on a narrow set of GCC/ELF targets and explicitly disabled on Apple, Windows, MinGW, Cygwin, and AIX.
- `ZSTD_TRACE` defaults to the weak-symbol capability. If tracing is disabled, the hook declarations and trace structs are omitted entirely.
- At runtime, the library is expected to call begin hooks, receive a nonzero `ZSTD_TraceCtx` when tracing is active, and pass that token to the corresponding end hook.

## Dependencies
- Only `<stddef.h>` directly.
- Forward declarations for `ZSTD_CCtx_s`, `ZSTD_DCtx_s`, and `ZSTD_CCtx_params_s` avoid pulling in heavier headers.
- `zstd_internal.h` conditionally includes this header and otherwise forces `ZSTD_TRACE` to 0.

## Integration Points
- The header is consumed by internal zstd code that wants optional observability with near-zero overhead when tracing is unavailable.
- External platforms can provide real implementations of the weak hook symbols to collect timing or metadata.
- The comment that `version` must remain the first `ZSTD_Trace` field makes this a small cross-version ABI contract.

## Risks
- Weak-symbol behavior is platform-specific; incorrect enablement would break either builds or hook resolution.
- Consumers must check `version` before interpreting later fields, since the struct is explicitly not guaranteed stable beyond that guard.
- Because the hooks are declared but not implemented here, missing or mismatched external tracing code can silently disable observability.

## Test/Build Signals
- Build signals come from whether the target defines `ZSTD_HAVE_WEAK_SYMBOLS` as expected.
- Link tests on ELF targets can confirm an external tracing object overrides the weak hooks.
- Runtime tracing tests should verify begin/end pairing and that disabled builds compile with `ZSTD_TRACE == 0`.
