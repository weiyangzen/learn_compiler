# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_lrzip.c

## Purpose
This file adds `lrzip` compression support to archive writers by driving the external `lrzip` executable with selected compression mode and level options.

## Important APIs/Data Structures
- `struct write_lrzip` stores `pdata`, an integer compression level, and an enum selecting `lzma`, `bzip2`, `gzip`, `lzo`, `none`, or `zpaq` mode.
- Public constructor: `archive_write_add_filter_lrzip`.
- Callbacks: `archive_write_lrzip_options`, `archive_write_lrzip_open`, `archive_write_lrzip_write`, `archive_write_lrzip_close`, `archive_write_lrzip_free`.
- Uses `struct archive_string` to build the subprocess command line.

## Control Flow
Construction allocates state and a program wrapper for `"lrzip"`, installs callbacks, marks the filter as `ARCHIVE_FILTER_LRZIP`, emits a warning about using an external program, and returns `ARCHIVE_WARN`. Options can select a compression backend string and a numeric level `1` through `9`; unknown values return `ARCHIVE_WARN`. Open builds a command beginning with `lrzip -q`, appends a mode switch (`-b`, `-g`, `-l`, `-n`, `-z`) when requested, appends `-L <digit>` if a level was configured, then launches the subprocess. Write, close, and free simply forward to generic external-program helpers.

## Dependencies
- Includes `archive_string.h` and `archive_write_private.h`.
- Depends entirely on libarchive’s subprocess compression helper layer and on the runtime presence of `lrzip`.

## Integration Points
- Reachable through direct constructor calls and the generic dispatch tables.
- Plugs into the standard write filter chain from `archive_write.c`.
- Higher-level option-setting code can configure its mode/level through the filter options interface.

## Risks
- There is no in-process fallback; success depends on `lrzip` being installed and callable.
- Command construction is simple and fixed-format; adding richer lrzip options would require extending this file manually.
- Unsupported option values return only `ARCHIVE_WARN`, so final user-visible diagnostics depend on the caller’s broader option-resolution logic.

## Test/Build Signals
- Runtime tests should verify command synthesis for each compression mode and level, not just process launch success.
- The constructor’s warning return is part of the API contract and should be covered.
- Since all compression happens externally, CI environments need explicit handling if `lrzip` is absent.
