# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_zstd.c

## Purpose
This file implements libarchive's Zstandard write filter. It supports both native in-process zstd streaming and a fallback that shells out to the `zstd` command-line program.

## Important APIs/Data Structures
- `archive_write_add_filter_zstd(struct archive *)`: allocates and registers the filter.
- `struct private_data`: tracks compression level, worker threads, long-distance mode, optional frame-splitting state, totals, and either a `ZSTD_CStream` or fallback program state.
- Option parsing helpers: `string_to_number()` and native-only `string_to_size()`.
- `archive_compressor_zstd_options(...)`: accepts `compression-level`, `threads`, `long`, and in native mode `frame-per-file`, `min-frame-in/out`, and `max-frame-in/out`.
- Native callbacks: `archive_compressor_zstd_open/write/flush/close/free`.
- Native helper: `drive_compressor(...)` manages streaming and optional frame resets.
- Fallback path uses `__archive_write_program_*` helpers.

## Control Flow
Filter creation initializes defaults, allocates state, and either constructs a `ZSTD_CStream` or prepares external-program fallback state. In the native path, `open()` allocates the output buffer, installs the write callback, initializes the zstd stream at the selected compression level, enables checksum generation, applies worker-thread and long-distance parameters, and returns ready for writes. `write()` passes input to `drive_compressor()` in running mode. That helper repeatedly calls `ZSTD_compressStream`, `ZSTD_endStream`, or `ZSTD_CCtx_reset` based on an explicit state machine (`running`, `finishing`, `resetting`), updates per-frame and total counters, forces frame boundaries when configured size thresholds are crossed, and flushes output to `f->next_filter` when the output buffer fills or a flush/finish requires it. `flush()` may trigger a frame end when `frame-per-file` is active; `close()` forces the final finishing state. The fallback branch synthesizes a `zstd` command line with `--no-check`, fast/ultra/threads/long flags as needed and streams bytes through the generic program filter helpers.

## Dependencies
- Compile-time gates: `HAVE_ZSTD_H` and `HAVE_ZSTD_compressStream`.
- Native zstd APIs: `ZSTD_createCStream`, `ZSTD_initCStream`, `ZSTD_CCtx_setParameter`, `ZSTD_compressStream`, `ZSTD_endStream`, `ZSTD_CCtx_reset`, `ZSTD_maxCLevel`, `ZSTD_minCLevel`, `ZSTD_cParam_getBounds`, `ZSTD_getErrorName`.
- Platform helpers for `threads=0`: `sysconf(_SC_NPROCESSORS_ONLN)` or Windows processor-count APIs.
- Libarchive internals: filter allocation, downstream writes, archive strings, and error reporting.
- Fallback execution support from the shared program filter subsystem.

## Integration Points
- Registers as `ARCHIVE_FILTER_ZSTD`.
- Uses `flush` in addition to the normal write/close hooks, which matters for archive formats that flush between entries.
- Shares external-program fallback infrastructure with LZ4/LZOP and any user-configured program filters.
- Frame-splitting options are native-only and let higher layers align zstd frames with archive file boundaries or size policies.

## Risks
- Runtime behavior differs significantly between native and fallback builds: native mode enables checksums and optional frame partitioning, while fallback mode hardcodes `--no-check`.
- The state machine for `running`/`finishing`/`resetting` is more complex than a single-stream compressor and could mis-handle flush boundaries.
- Accepted compression-level ranges depend on the linked zstd version, especially for negative fast levels and minimum-level support.
- `frame-per-file` and min/max frame thresholds are available only when native streaming support is compiled in, so option portability is limited.

## Test/Build Signals
- Build signal: when native zstd streaming is unavailable, registration still succeeds via an external `zstd` program and returns `ARCHIVE_WARN`.
- Option-validation signal: bad numeric or size values return `ARCHIVE_WARN`; AIX additionally clamps high compression levels.
- Runtime signal: native zstd errors are surfaced through `ZSTD_getErrorName`, which makes failure diagnostics more specific than many other compressors here.
- Feature signal: tests should cover native flush semantics, frame-reset behavior, and fallback command construction separately.
