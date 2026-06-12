# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_grzip.c

## Purpose
This file adds `grzip` compression support to archive writers by wrapping the external `grzip` program. There is no in-process compression backend here.

## Important APIs/Data Structures
- `struct write_grzip` only stores `struct archive_write_program_data *pdata`.
- Public constructor: `archive_write_add_filter_grzip`.
- Callbacks: `archive_write_grzip_options`, `archive_write_grzip_open`, `archive_write_grzip_write`, `archive_write_grzip_close`, `archive_write_grzip_free`.

## Control Flow
Construction allocates state, allocates an external-program wrapper for `"grzip"`, installs callbacks, sets filter name/code, records a warning about using an external program, and returns `ARCHIVE_WARN`. The options callback deliberately accepts nothing and returns `ARCHIVE_WARN` so the higher-level option supervisor can decide whether an option was unsupported globally. Open launches the external program via `__archive_write_program_open`, write forwards buffers to `__archive_write_program_write`, close finalizes the subprocess with `__archive_write_program_close`, and free releases the wrapper plus state.

## Dependencies
- Includes `archive_write_private.h` and shared archive headers.
- Entire implementation depends on libarchive’s generic external-program helper layer.
- Requires `grzip` to be available in the runtime environment for successful use.

## Integration Points
- Reachable through filter dispatch by code or name as well as direct setup.
- Lives in the normal filter chain from `archive_write.c`, but all actual compression happens in a child process.
- Shares subprocess behavior patterns with lrzip and fallback branches of gzip/bzip2.

## Risks
- Runtime availability of `grzip` is external to libarchive; build success does not guarantee operational success.
- Unsupported options silently bubble up as warnings rather than local failures, so diagnosing configuration mistakes depends on the caller’s option-supervision path.
- External-program filters tend to have portability, quoting, and environment-path sensitivity not present in library-backed filters.

## Test/Build Signals
- Tests must distinguish compile-time support from runtime availability of the `grzip` executable.
- Option handling should be checked to ensure unsupported options are surfaced correctly by the higher layer.
- The constructor’s `ARCHIVE_WARN` return is an important behavioral contract for callers to handle.
