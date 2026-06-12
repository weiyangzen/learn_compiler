# Research: sources/cmake/Utilities/cmzstd/lib/zstd_errors.h

## Purpose

This header isolates Zstandard's public error-code enumeration and the function that maps a `ZSTD_ErrorCode` to a human-readable string. It exists so callers can interpret zstd failures without depending on internal implementation headers.

## Important APIs/Data Structures

- The central data structure is the `ZSTD_ErrorCode` enum.
- Stable low-numbered values cover categories such as generic failure, unknown prefixes, unsupported versions or parameters, corruption, bad checksums, dictionary failures, allocation problems, bad source/destination sizing, and no-forward-progress conditions.
- `ZSTD_getErrorString(ZSTD_ErrorCode code)` exposes the string conversion API for those enums.
- The header also defines its own symbol visibility macro family: `ZSTDERRORLIB_VISIBLE`, `ZSTDERRORLIB_HIDDEN`, and `ZSTDERRORLIB_API`.

## Control Flow

- There is almost no runtime control flow here; the file is declarative.
- The only real flow is compile-time: visibility macros resolve differently for GCC-style visibility, Windows DLL import/export, or plain default symbols.
- The comments define semantic control flow for consumers: use enum names rather than raw numeric values, treat only values below `100` as stable, and prefer `ZSTD_isError()` from `zstd.h` when checking generic failure status.

## Dependencies

- The header is standalone aside from compiler predefined macros and optional C++ linkage guards.
- It does not include `zstd.h`; instead `zstd.h` includes it.

## Integration Points

- `zstd.h` imports this header to expose `ZSTD_ErrorCode` in APIs such as `ZSTD_getErrorCode`.
- Any code path that wants structured zstd failure handling can compare against these enum constants and then render text with `ZSTD_getErrorString`.
- The visibility macros align this small header with the same shared-library conventions used by the main zstd API.

## Risks

- The file explicitly warns that only values below `100` are stable and that pre-`1.3.1` links did not pin values, so persisting or pattern-matching raw integers is brittle.
- The comments say this API should be used with static linking only; a consumer assuming full dynamic-link stability would be taking on version-coupling risk.
- `ZSTD_error_maxCode` is called out as not stable and not for direct use, so range checks against it are unsafe.

## Test/Build Signals

- The header's build signal is ABI consistency: if it compiles together with `zstd.h` and the matching library objects, the enum contract and symbol export path line up.
- There are no executable tests here, but the comments themselves encode versioning expectations that downstream tests should respect.
- The separation of error definitions into a dedicated header is also a maintenance signal: error handling is intended to remain usable without pulling in the full declaration surface of `zstd.h`.
