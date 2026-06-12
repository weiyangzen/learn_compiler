# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_7zip.c

## Purpose
This file implements libarchive’s 7-Zip writer, including entry collection, per-file metadata capture, compression setup, temporary staging of encoded payloads, and synthesis of 7z container headers.

## Important APIs/Data Structures
- `struct _7zip`: master writer state with temp-file tracking, per-entry counters, CRCs, compression options, active compression stream, coder description, UTF-16LE string conversion, write buffer, ordered file lists, and an RB tree for empty-directory deduplication.
- `struct file`: stored metadata for one archive member, including UTF-16LE name, size, timestamps, mode, CRC, empty/dir flags, and linked-list/RB-tree links.
- `struct la_zstream` and `struct coder`: generic compression abstraction used to swap COPY/DEFLATE/BZIP2/LZMA1/LZMA2/PPMD/ZSTD encoders behind a common interface.
- Public setter: `archive_write_set_format_7zip`.
- Main callbacks: `_7z_options`, `_7z_write_header`, `_7z_write_data`, `_7z_finish_entry`, `_7z_close`, `_7z_free`.

## Control Flow
- `archive_write_set_format_7zip` allocates writer state, selects a default compressor based on compile-time availability, initializes the RB tree and file lists, and installs format callbacks.
- `_7z_options` parses `compression`, `compression-level`, and `threads`, rejecting unsupported codecs or out-of-range levels based on build capabilities.
- `_7z_write_header` lazily initializes UTF-16LE conversion, materializes a `struct file` from the entry, updates archive-wide counters, initializes the compressor on the first non-empty member, and immediately streams symlink targets as synthetic file bodies.
- `_7z_write_data` and `compress_out` feed input through the active encoder, update CRCs, and write compressed output into a temporary file via `write_to_temp`.
- `_7z_finish_entry` pads unread tail bytes with nulls, records the per-file CRC, and accumulates compressed/uncompressed totals.
- `_7z_close` finalizes payload compression, builds the 7z metadata header with `make_header`/`make_streamsInfo`, optionally compresses that header again as an EncodedHeader, writes the 32-byte 7z start header, then copies staged bytes from the temp file to the client output.

## Dependencies
- Optional codec libraries: zlib, bzip2, liblzma, zstd, and PPMd support via `archive_ppmd7_private.h`.
- Libarchive internals: `archive_rb`, `archive_string_conversion_to_charset`, `archive_entry_*`, `archive_endian`, CRC helpers, NTFS time conversion helpers.
- Temporary-file and file I/O helpers: `__archive_mktemp`, `read`, `write`, `lseek`, `close`.

## Integration Points
- The file plugs into the generic writer framework through `struct archive_write` callbacks and `__archive_write_output` only at final emission time; until then it stages into a temp file.
- Header generation depends on accurate metadata captured in `struct file`, especially UTF-16LE names, timestamp presence bitmaps, attributes, and per-file CRCs.
- Compression option handling must stay aligned with build-time codec availability and with the header coder description that downstream 7z readers interpret.

## Risks
- The implementation is state-heavy: incorrect totals, CRC flags, or coder properties will corrupt the final container even if file data compression succeeded.
- Temporary-file staging means close-time failures can invalidate the whole archive late in the process and increases I/O cost for large archives.
- Header compression behavior intentionally differs based on file count and codec support; subtle changes here affect compatibility with external 7z tools.
- Filename conversion to UTF-16LE and symlink target conversion to UTF-8 are failure points for non-ASCII archives.

## Test/Build Signals
- Behavior is highly feature-gated by `HAVE_ZLIB_H`, `HAVE_BZLIB_H`, `HAVE_LZMA_H`, `HAVE_ZSTD_H`, `HAVE_ZSTD_compressStream`, and platform CPU-count discovery.
- Strong regression coverage should span every supported codec, empty-only archives, single-file header-copy behavior, symlink payload encoding, duplicate empty directories, timestamp/attribute emission, and close-time temp-file replay.
