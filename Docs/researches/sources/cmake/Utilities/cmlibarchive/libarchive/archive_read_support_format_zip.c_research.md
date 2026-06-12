# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_zip.c

## Purpose
This file implements libarchive's ZIP reader, covering both streamable and seekable inputs. It parses local headers and central directory records, decodes ZIP metadata extensions, manages decryption state, dispatches to per-compression decompressors, and populates `archive_entry` objects with normalized pathname, mode, time, ownership, symlink, and optional Mac metadata information.

## Important APIs/data structures
- `struct zip`: per-reader state for the format handler. It tracks archive-wide directory offsets, in-memory entry indexes, current entry progress, CRC function, decompressor instances (`z_stream`, `lzma_stream`, `bz_stream`, `ZSTD_DStream`, PPMd state), charset converters, and decryption buffers/contexts.
- `struct zip_entry`: per-file metadata assembled from local headers and optionally central directory records. It stores offsets, sizes, ownership, times, mode, ZIP flags, compression method, AES metadata, and a resource-fork lookup name for Mac extension handling.
- Registration entry points:
  - `archive_read_support_format_zip()`
  - `archive_read_support_format_zip_streamable()`
  - `archive_read_support_format_zip_seekable()`
- Read-path entry points:
  - `archive_read_format_zip_streamable_read_header()`
  - `archive_read_format_zip_seekable_read_header()`
  - `archive_read_format_zip_read_data()`
  - `archive_read_format_zip_read_data_skip_streamable()`
  - `archive_read_format_zip_read_data_skip_seekable()`
  - `archive_read_format_zip_cleanup()`
- Core helpers:
  - `zip_read_local_file_header()`
  - `process_extra()`
  - `slurp_central_directory()`
  - `consume_end_of_file_marker()`
  - decryption initializers `init_traditional_PKWARE_decryption()`, `init_WinZip_AES_decryption()`, `read_decryption_header()`
  - decompression readers such as `zip_read_data_none()`, `zip_read_data_deflate()`, `zip_read_data_zipx_xz()`, `zip_read_data_zipx_ppmd()`, `zip_read_data_zipx_bzip2()`, `zip_read_data_zipx_zstd()`
- Supporting indexes:
  - two red-black trees (`tree`, `tree_rsrc`) sort seekable entries by local-header offset and Mac resource-fork name.

## Control flow
`archive_read_support_format_zip()` registers both streamable and seekable handlers. At runtime the read core bids between them: the streamable bidder only peeks at leading PK signatures, while the seekable bidder seeks to the file tail, finds EOCD/Zip64 EOCD records, and wins with a slightly higher bid when random access is available.

In streaming mode, `archive_read_format_zip_streamable_read_header()` scans forward for the next `PK\003\004` local header and builds a single reusable `zip_entry`. In seekable mode, `archive_read_format_zip_seekable_read_header()` first calls `slurp_central_directory()` to build the in-memory entry set, then iterates entries by on-disk local-header offset and optionally joins `__MACOSX/...` resource-fork records back onto their parent entries.

Both modes converge in `zip_read_local_file_header()`. That routine resets per-entry counters, sets up default charset conversion, parses the local header, decodes filename bytes, processes extra fields, reconciles central-directory and local-header inconsistencies, normalizes path separators and directory trailing slashes, handles symlink payload extraction, sets `archive_entry` metadata, and initializes `entry_bytes_remaining`.

Data extraction runs through `archive_read_format_zip_read_data()`. On the first call it initializes decryption if required, then dispatches by compression method. Each decompressor updates compressed and uncompressed byte counters and sets `zip->end_of_entry` when complete. The common tail computes CRC, consumes ambiguous ZIP data-descriptor trailers with `consume_end_of_file_marker()`, and validates CRC and size fields unless testing options disable CRC checks.

Cleanup releases decompressor state, crypto/HMAC contexts, decrypted buffers, resource strings, and all allocated `zip_entry` nodes.

## Dependencies
- libarchive core reader interfaces: `archive_read_private.h`, `archive_private.h`, `archive.h`
- entry/model helpers: `archive_entry.h`, `archive_entry_locale.h`, `archive_time_private.h`
- binary decoding helpers: `archive_endian.h`
- balanced-tree container: `archive_rb.h`
- string conversion support: `archive_string` via `struct archive_string` members and charset conversion APIs
- crypto/digest helpers: `archive_cryptor_private.h`, `archive_hmac_private.h`, `archive_digest_private.h`
- compression backends gated by feature macros:
  - zlib
  - liblzma
  - bzip2
  - zstd
  - built-in PPMd support
- optional fallback CRC implementation from `archive_crc32.h` when zlib is absent

## Integration points
- Registers as a libarchive read format and conforms to the standard bidder/header/data/skip/cleanup callback contract.
- Produces `archive_entry` objects consumed by higher-level extraction/listing code.
- Uses archive passphrase iteration (`__archive_read_next_passphrase`, `__archive_read_reset_passphrase`) for encrypted entries.
- Relies on archive-wide charset conversion objects to decode names and symlink targets, especially UTF-8 and caller-selected `hdrcharset`.
- Exposes encryption capability and detection through `archive_read_format_zip_has_encrypted_entries()` and metadata/data encryption markers on `archive_entry`.
- Mac metadata integration is handled by reading hidden `__MACOSX` entries and passing bytes to `archive_entry_copy_mac_metadata()`.

## Risks
- The file is large and stateful; stream/seek, encryption, data-descriptor, and per-codec paths all share mutable `struct zip`, so regressions can cross mode boundaries.
- ZIP data-descriptor parsing is intentionally heuristic because the format is ambiguous; malformed archives may resynchronize incorrectly or produce delayed failures.
- Header reconciliation tolerates some inconsistencies with warnings, which is good for compatibility but can hide writer bugs.
- Charset conversion failures degrade to warnings for filenames/symlinks in some paths, so callers may see lossy names rather than hard failure.
- Symlink target extraction reads and sometimes decompresses the payload during header parsing, which is unusual and easy to break when changing data-path assumptions.
- Mac metadata support adds alternate indexing and entry matching logic that only exists in seekable mode.
- Feature coverage is compile-time dependent; unsupported compression or missing crypto libraries surface as runtime warnings/failures.

## Test/build signals
- Build signals are heavily macro-gated: `HAVE_ZLIB_H`, `HAVE_LZMA_H && HAVE_LIBLZMA`, `HAVE_BZLIB_H`, `HAVE_ZSTD_H && HAVE_LIBZSTD`, `HAVE_COPYFILE_H`, and crypto support determine active code paths.
- The `ignorecrc32` option explicitly exists “mostly useful for testing”, indicating test suites exercise corrupted or synthetic ZIP inputs without paying CRC costs.
- The `compat-2x`, `hdrcharset`, and `mac-ext` options expose compatibility knobs that likely correspond to regression coverage for legacy filenames and macOS metadata behavior.
- Good verification targets are:
  - streamable vs seekable parsing parity
  - Zip64 and data-descriptor archives
  - encrypted entries (traditional and WinZip AES)
  - UTF-8 and non-UTF-8 header names
  - symlink entries
  - ZIPX codecs behind each optional backend
  - `__MACOSX` metadata/resource-fork handling in seekable mode
