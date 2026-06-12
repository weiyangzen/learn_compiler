# Research: sources/cmake/Utilities/cmzstd/lib/deprecated/zbuff_common.c

## Purpose
This file is the minimal common support layer for the deprecated `ZBUFF_*` API family. It only forwards error classification and error-name lookup to the current zstd internal error subsystem.

## Important APIs/data structures
- `ZBUFF_isError(size_t errorCode)` -> `ERR_isError(errorCode)`
- `ZBUFF_getErrorName(size_t errorCode)` -> `ERR_getErrorName(errorCode)`
- No local data structures are defined; it is strictly a shim.

## Control flow
- Both functions are single-step wrappers with no local state.
- Callers from deprecated compression/decompression wrappers can continue using `ZBUFF_*` naming for error handling while the actual semantics remain owned by `error_private.h`.

## Dependencies
- `../common/error_private.h` for `ERR_isError()` and `ERR_getErrorName()`.
- `zbuff.h` for the deprecated API declarations.

## Integration points
- Supports external callers still using the legacy buffered API documented in `zbuff.h`.
- Keeps the deprecated layer source-compatible without duplicating the canonical zstd error tables or logic.

## Risks
- Very low implementation risk locally, but it inherits any semantic changes in zstd’s internal error-code model.
- Because it includes `error_private.h`, it depends on internal rather than public error machinery, so refactors of internal error naming can break the shim.

## Test/build signals
- The file is simple enough that regression coverage is mostly link-level: ensuring deprecated symbols still resolve and return the same answers as `ZSTD_isError()` / `ZSTD_getErrorName()`.
