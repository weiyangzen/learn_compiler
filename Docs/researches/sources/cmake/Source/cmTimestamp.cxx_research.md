# Research: sources/cmake/Source/cmTimestamp.cxx

## Purpose
Implements timestamp formatting utilities used by CMake commands, with support for current time, file modification time, UTC/local formatting, reproducible-build overrides, and several nonstandard format escapes.

## Important APIs/Data Structures
Main APIs are `CurrentTime`, `FileModificationTime`, `CreateTimestampFromTimeT`, `CreateUtcTimeTFromTm`, and `AddTimestampComponent`. The code uses libuv time/stat APIs (`uv_gettimeofday`, `uv_fs_stat`) and environment helpers from `cmSystemTools`.

## Control Flow
`CurrentTime` reads the current time with microsecond resolution, then optionally overrides it with `SOURCE_DATE_EPOCH`, zeroing microseconds for reproducible builds. `FileModificationTime` resolves Windows subst paths, stats the file through libuv, and forwards the result for formatting. `CreateTimestampFromTimeT` fills a `tm` in UTC or local time and walks the format string, delegating `%` escapes to `AddTimestampComponent`. That helper passes standard escapes to `strftime`, synthesizes special cases like `%s` and `%f`, hard-codes UTC-friendly results for `%Z`/`%z` on platforms whose `tm` cannot represent them well, and includes AIX- and MinGW-specific workarounds.

## Dependencies
Depends on libc time APIs, libuv, `cmStringAlgorithms`, and `cmSystemTools`.

## Integration Points
Used by commands that expose timestamp formatting such as `string(TIMESTAMP ...)` and `file(TIMESTAMP ...)`, though those callers are outside this subset.

## Risks
This file is platform-sensitive and manipulates process environment variables (`TZ`, `XPG_SUS_ENV`) transiently. Errors in those branches can produce incorrect timestamps, global side effects, or nonportable behavior. `SOURCE_DATE_EPOCH` parsing failure exits the process with code 27, which is unusually strong behavior.

## Test/Build Signals
Tests should cover UTC/local formatting, `%s` and `%f`, `SOURCE_DATE_EPOCH`, missing files, and platform-specific `%z`/`%Z` behavior where possible. Successful compilation against libuv and target platform headers is the main build signal.
