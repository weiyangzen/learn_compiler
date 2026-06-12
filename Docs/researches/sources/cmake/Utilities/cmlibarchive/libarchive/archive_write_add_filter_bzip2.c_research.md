# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_bzip2.c

## Purpose
This file implements the bzip2 output filter for archive writers. It supports both in-process compression through `libbz2` and a fallback mode that shells out to an external `bzip2` program when the library backend is unavailable.

## Important APIs/Data Structures
- `struct private_data` stores compression level and either in-process `bz_stream` state plus output buffer/statistics or external-program state.
- Public entry: `archive_write_add_filter_bzip2`.
- Compatibility entry for old APIs: `archive_write_set_compression_bzip2`.
- Callbacks: `archive_compressor_bzip2_options`, `archive_compressor_bzip2_open`, `archive_compressor_bzip2_write`, `archive_compressor_bzip2_close`, `archive_compressor_bzip2_free`.
- In library mode, `drive_compressor` encapsulates the stream pump loop.

## Control Flow
Construction allocates filter state, installs callbacks, sets default compression level 9, and either returns `ARCHIVE_OK` for libbz2 mode or allocates an external program wrapper and returns `ARCHIVE_WARN`. Option parsing only recognizes `compression-level`, accepting `'0'` through `'9'` and normalizing `0` to level 1. In libbz2 mode, open sizes an output buffer based on archive block size, initializes `bz_stream`, and calls `BZ2_bzCompressInit`. Write updates `total_in`, sets `next_in`, and drives compression until all input is consumed, flushing full output blocks downstream as needed. Close runs a finishing compression pass, writes remaining bytes, and ends the bz2 stream. External-program mode instead constructs a shell command like `bzip2 -9` and forwards open/write/close/free to generic program helpers.

## Dependencies
- Includes `archive_write_private.h` and optionally `<cm3p/bzlib.h>`.
- Uses `__archive_write_filter` for downstream writes and `__archive_write_program_*` helpers for external fallback.
- Pulls block-size settings from `archive_write.c`.

## Integration Points
- Can be installed directly, by numeric code dispatch, or by name dispatch.
- Participates in the generic writer filter chain managed by `archive_write.c`.
- The external-program path integrates with libarchive’s subprocess-based compression abstraction when bundled library support is absent.

## Risks
- Behavior differs materially between libbz2 and external-program modes, including return status (`ARCHIVE_OK` vs `ARCHIVE_WARN`) and available diagnostics.
- Compression failure paths treat unexpected bz2 statuses as fatal programmer/internal errors, so backend mismatches can hard-stop writes.
- The file uses const-correctness casts around bzlib APIs, which is safe in context but brittle if buffers or API expectations change.

## Test/Build Signals
- Both backend modes need coverage: native libbz2 builds and no-libbz2 builds that rely on external `bzip2`.
- Compression-level option parsing and boundary flush behavior are important regression areas.
- The compatibility wrapper for pre-4.0 API should remain covered while old entry points are supported.
