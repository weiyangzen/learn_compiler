# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_rar.c

## Purpose
This file implements libarchive's legacy RAR reader for `archive_read`. It registers the `rar` format, detects RAR signatures including self-extracting stubs, parses archive and file headers, exposes metadata through `archive_entry`, and streams file payloads either as stored bytes or through an in-file decompressor for classic RAR compression methods. It also owns multivolume navigation, legacy filter execution, and CRC validation for extracted entries.

## Important APIs/Data Structures
`archive_read_support_format_rar` is the public registration entry point. It allocates `struct rar`, initializes encryption-detection state, and wires the format into `__archive_read_register_format` with bid, options, header, data, skip, seek, cleanup, capability, and encryption-query callbacks.

`struct rar` is the central state carrier. It stores archive header flags, current file metadata, multivolume bookkeeping (`dbo`, `cursor`, `nodes`), decompression state (`maincode`, `offsetcode`, `lengthcode`, `lzss`, `ppmd7_context`, `br`), filter state (`struct rar_filters`), string conversion handles, CRC state, and output buffering (`unp_buffer`, offsets, bytes remaining/unconsumed).

The main callbacks are:
- `archive_read_format_rar_bid` for signature matching and SFX scanning.
- `archive_read_format_rar_options` for the `hdrcharset` option via archive string conversion helpers.
- `archive_read_format_rar_read_header` and helper `read_header` for main/file/subheader parsing.
- `archive_read_format_rar_read_data`, which dispatches to `read_data_stored` or `read_data_compressed`.
- `archive_read_format_rar_read_data_skip` and `archive_read_format_rar_seek_data`.
- `archive_read_format_rar_cleanup` for teardown.

Important decompression helpers include `parse_codes`, `read_next_symbol`, `expand`, `copy_from_lzss_window_to_unp`, `parse_filter`, `run_filters`, and the bit-reader helpers around `struct rar_br`. PPMd blocks are handled through `archive_ppmd7_private.h` callbacks and `ppmd_read`.

## Control Flow
Registration starts in `archive_read_support_format_rar`, which allocates `struct rar` and publishes the format callbacks. Format bidding returns `30` on a direct RAR signature or when a signature is found inside an MZ/ELF self-extracting wrapper; otherwise it declines.

Header processing begins in `archive_read_format_rar_read_header`. It initializes archive-format metadata, detects self-extracting stubs on the first header, then loops over base headers. `MARK_HEAD` validates the magic bytes, `MAIN_HEAD` captures archive flags and rejects metadata-encrypted archives, `FILE_HEAD` and `NEWSUB_HEAD` delegate to `read_header`, and other header types are skipped after header-CRC verification. `ENDARC_HEAD` terminates the archive.

`read_header` parses the file-specific header body, validates header CRC, rejects solid archives outright, loads size/timestamp/mode/name fields, handles Unicode and string-conversion cases, and prepares per-entry decompression state. The function also sets up multivolume offsets and entry metadata that later drive read/seek behavior.

Data extraction starts in `archive_read_format_rar_read_data`. Stored entries go through `read_data_stored`, which hands back direct slices from `__archive_read_ahead`, updates offsets and CRC, and supports seamless continuation into following volume segments when `FHD_SPLIT_AFTER` is set. Compressed entries go through `read_data_compressed`, which loops until it can return buffered output, filter output, EOF, or error.

Inside `read_data_compressed`, the implementation alternates between four activities: flushing already-produced output, copying bytes from the LZSS window, decoding new compressed symbols, and applying pending filters. `parse_codes` builds Huffman/PPMd tables for a new block. `expand` is the core legacy RAR virtual-machine loop: it decodes literals, repeat-offset commands, match lengths/distances, table resets, and filter declarations, writing into the circular LZSS window. `run_filters` executes RAR VM filters against buffered window ranges before those bytes are exposed to libarchive callers.

Skip and seek are special cases. `archive_read_format_rar_read_data_skip` consumes unread compressed bytes and recursively advances across split multivolume members. `archive_read_format_rar_seek_data` only supports stored entries; it computes the logical-to-physical offset mapping across `dbo` segments, seeks underlying input, resets libarchive read state, and rejects seeks on compressed entries.

## Dependencies
The file depends heavily on libarchive private reader APIs: `__archive_read_register_format`, `__archive_read_ahead`, `__archive_read_consume`, `__archive_read_seek`, `__archive_reset_read_data`, `archive_set_error`, and `archive_check_magic`.

Metadata integration uses `archive_entry`, `archive_entry_locale`, and archive string conversion helpers for pathname/symlink decoding. Endianness helpers come from `archive_endian.h`. CRC is computed through zlib `crc32` when available, otherwise libarchive's fallback CRC implementation.

Compression-specific dependencies are internal: PPMd support from `archive_ppmd7_private.h`, plus this file's own Huffman/LZSS/filter VM machinery. Standard C library dependencies include allocation, asserts, time handling, and optional `errno.h`.

## Integration Points
The primary integration point is libarchive's read-format vtable: consumers enable this file through `archive_read_support_format_rar`, then interact only through normal `archive_read_next_header`, `archive_read_data`, `archive_read_data_skip`, and `archive_seek_data` flows.

This implementation also feeds libarchive's encryption capability reporting through `archive_read_support_format_rar_capabilities` and `archive_read_format_rar_has_encrypted_entries`. Entry metadata is surfaced by populating `archive_entry` fields for path, type, mode, timestamps, symlinks, and encryption flags.

At the I/O boundary, the code assumes libarchive filter/reader layers provide a seekable or streaming backend and uses `read_data_is_posix_read` / `read_data_requested` to cap returned chunks when direct stored reads are exposed.

## Risks
The largest behavioral limitation is explicit rejection of several valid-but-unsupported RAR features: metadata encryption, file encryption, and solid archives. Any caller expecting broad RAR compatibility will see fatal errors on those cases rather than degraded extraction.

The decompression path is complex and stateful. `read_data_compressed`, `expand`, multivolume rollover in `rar_read_ahead`, and filter execution all mutate shared offsets and buffers. That creates risk around edge cases such as truncated archives, malformed Huffman tables, filter-induced state corruption, and off-by-one errors in circular-window handling.

The file uses recursion as a control mechanism in places such as `read_data_compressed` and multivolume skip paths; `MAX_COMPRESS_DEPTH` limits one class of runaway recursion, but the general structure is still harder to reason about than an explicit iterative state machine.

Seeking is only implemented for stored entries. Any higher-level feature that assumes generic random access across compressed RAR members will fail with `ARCHIVE_FAILED`.

## Test/Build Signals
Build-time signals are visible through conditional includes and feature fallbacks: `HAVE_ZLIB_H` toggles between zlib and `archive_crc32.h`, and the implementation relies on private PPMd support being available through libarchive internals. The file advertises encryption capabilities even though actual encrypted-entry handling currently fails at read time, which is an important compatibility signal for tests.

Test-worthy behaviors exposed by the code include:
- direct signature and SFX bidding,
- `hdrcharset` option handling,
- rejection paths for solid archives and encrypted headers,
- stored-entry seek behavior across split volumes,
- header CRC and file CRC failure handling,
- truncated compressed-data detection,
- filter parsing/execution on legacy RAR VM blocks,
- multivolume continuation in both read and skip paths.

Because the file contains many explicit `archive_set_error` branches with format-specific messages, those messages and return codes are strong in-file indicators of the scenarios existing tests should exercise.
