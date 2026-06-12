# Research: sources/cmake/Utilities/cmzstd/lib/common/error_private.c

## Purpose

`error_private.c` centralizes the mapping from private/internal Zstandard error codes to human-readable strings so the binary contains one authoritative error-text table.

## Important APIs and Data Structures

The only function is `ERR_getErrorString(ERR_enum code)`. Its effective data structure is the switch table over `PREFIX(...)` error-code enumerators defined in the public/private error headers.

## Control Flow

The function has two compile-time modes. With `ZSTD_STRIP_ERROR_STRINGS` defined, it ignores the code and returns a generic placeholder. Otherwise it switches over the internal error enum and returns a specific string for each supported case, falling back to `"Unspecified error code"` for `maxCode` or unknown values.

## Dependencies

It includes `error_private.h`, which in turn provides `ERR_enum`, `PREFIX(...)`, and the relation to `zstd_errors.h`.

## Integration Points

`ERR_getErrorName()` in `error_private.h` depends on this implementation, and the higher-level `FSE_getErrorName()`/`HUF_getErrorName()` wrappers in `entropy_common.c` forward through it. This file therefore underpins user-visible diagnostics throughout the common entropy code.

## Risks

The main maintenance risk is drift between the enum list and the string switch: new error codes need corresponding strings or they will collapse into the generic fallback. Stripping strings is useful for size-sensitive builds, but it reduces diagnostic quality and needs to remain an intentional opt-in.

## Test/Build Signals

Signals include unit tests that map representative error codes to expected names, compile coverage with and without `ZSTD_STRIP_ERROR_STRINGS`, and checks that newly introduced enum values are not left unmapped.
