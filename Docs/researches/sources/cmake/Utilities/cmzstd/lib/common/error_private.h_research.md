# Research: sources/cmake/Utilities/cmzstd/lib/common/error_private.h

## Purpose

`error_private.h` is Zstandard's private error-handling layer. It defines the internal error-code encoding scheme, helpers for testing and decoding error values, and debugging-aware macros for returning or forwarding errors with optional trace output.

## Important APIs and Data Structures

Important pieces are `ERR_enum`, `ERROR(name)`, `ZSTD_ERROR(name)`, `ERR_isError(size_t)`, `ERR_getErrorCode(size_t)`, `ERR_getErrorName(size_t)`, `CHECK_V_F`, `CHECK_F`, `RETURN_ERROR_IF`, `RETURN_ERROR`, and `FORWARD_IF_ERROR`. `_force_has_format_string()` and `_FORCE_HAS_FORMAT_STRING(...)` are small helper mechanisms that enforce variadic-format correctness even under strict compilation modes.

## Control Flow

The runtime helpers are tiny. `ERR_isError()` checks whether a `size_t` return value is encoded as a negative internal error. `ERR_getErrorCode()` converts that encoded value back to the enum. The return/forward macros wrap common branch patterns: test a condition or subcall, optionally emit `RAWLOG()` diagnostics, and return the encoded error code immediately.

## Dependencies

The file includes `../zstd_errors.h` for the enum list, `compiler.h`, `debug.h`, and `zstd_deps.h` for `size_t`. It depends on the debug layer for optional logging and on the compiler layer for inline/unused attributes.

## Integration Points

This header is used across Zstandard common code as the standard error-return protocol. `entropy_common.c` uses `ERROR(...)` and `ERR_isError()`, while `error_private.c` provides the string lookup implementation declared here. The macros also standardize how error diagnostics integrate with debug logging.

## Risks

Because the error protocol encodes negatives into `size_t`, every caller must consistently use the provided helpers rather than ordinary signed comparisons. Macro misuse can also create surprising control flow if passed expressions with side effects. The variadic debug-return macros are powerful but make the API more preprocessor-heavy and therefore harder to reason about in refactors.

## Test/Build Signals

Useful signals include unit tests that verify `ERR_isError()` and `ERR_getErrorCode()` round-trip correctly, compile coverage of the variadic macros under strict warning levels, and debug-build checks that `RETURN_ERROR*` and `FORWARD_IF_ERROR` emit useful traces without changing non-debug semantics.
