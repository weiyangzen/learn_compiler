# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_zip.c

## Purpose
This file implements libarchive's ZIP writer. It translates `archive_entry` objects into local file headers and central-directory records, streams file data through optional compression and optional encryption, tracks CRC and Zip64 requirements, and writes the closing central directory structures required by classic ZIP and Zip64 archives.

## Important APIs/Data Structures
- `archive_write_set_format_zip(struct archive *)`: registers the ZIP writer and allocates `struct zip`.
- Option and convenience setters: `archive_write_zip_options`, plus explicit setters like `archive_write_zip_set_compression_deflate/store/bzip2/zstd/lzma/xz`.
- Writer callbacks: `archive_write_zip_header`, `archive_write_zip_data`, `archive_write_zip_finish_entry`, `archive_write_zip_close`, `archive_write_zip_free`.
- `struct zip`: the central writer state. It tracks requested/default compression, encryption mode, thread count, CRC routine, central-directory segment chain, output byte counts, current entry metadata, compression/encryption contexts, charset conversion handles, and a shared buffer used for compression and encryption output.
- `struct cd_segment`: linked-list buffer blocks used to accumulate central-directory bytes without requiring one large contiguous allocation.
- `struct trad_enc_ctx`: traditional PKWARE encryption key state.
- Compression stream union: zlib, bzip2, zstd, and liblzma state are stored in one union and selected by `entry_compression`.
- Helpers like `cd_alloc`, `path_length`, `write_path`, `copy_path`, `get_sconv`, `init_traditional_pkware_encryption`, and `init_winzip_aes_encryption` support central-directory staging, path encoding, and crypto setup.

## Control Flow
1. `archive_write_set_format_zip` validates state, frees any previous format, allocates `struct zip`, chooses default compression and thread settings, allocates the shared work buffer, and installs ZIP-specific callbacks.
2. `archive_write_zip_options` accepts format options such as `compression`, `compression-level`, `threads`, `encryption`, `experimental`, `fakecrc32`, `hdrcharset`, and `zip64`, validating each against build capabilities.
3. `archive_write_zip_header` validates pathname and file type, enforces Zip64 policy for large files, normalizes paths on Windows, clones the entry, translates pathname/symlink text through an output charset, sets UTF-8 flags when appropriate, chooses compression and minimum ZIP version, prepares local and central-directory headers, and initializes per-entry counters and crypto state.
4. `archive_write_zip_data` truncates the caller's chunk to the remaining allowed uncompressed size, lazily initializes encryption, then either stores data directly or pushes it through the chosen compressor. Full output buffers are optionally encrypted, written with `__archive_write_output`, and accounted into compressed/uncompressed counters and the archive-wide byte count. CRC is updated on plaintext input unless WinZip AES AE-2 suppresses it.
5. `archive_write_zip_finish_entry` flushes the active compressor, writes the WinZip AES authentication code if needed, emits the trailing data descriptor when sizes/CRC were deferred, patches the in-memory central-directory record with final sizes and offsets, and adds Zip64 extra fields when 32-bit fields overflow.
6. `archive_write_zip_close` streams all accumulated central-directory segments, conditionally writes Zip64 end-of-central-directory records and locator, and always writes the classic end-of-central-directory record.
7. `archive_write_zip_free` frees central-directory segments, buffer memory, cloned entry state, and crypto contexts.

## Dependencies
- Libarchive core: `archive_write_private.h`, `archive_write_set_format_private.h`, `archive_private.h`, `archive.h`.
- Metadata/text conversion: `archive_entry.h`, `archive_entry_locale.h`, charset conversion helpers, and Windows path normalization helper `__la_win_entry_in_posix_pathseparator`.
- Time and endian helpers: `archive_time_private.h`, `archive_endian.h`.
- Crypto support: `archive_cryptor_private.h`, `archive_hmac_private.h`, `archive_random_private.h`, PBKDF2/HMAC/AES-CTR helpers.
- Compression backends: zlib, bzip2, zstd, and liblzma via their feature macros.
- Fallback CRC implementation when zlib is missing: `archive_crc32.h`.

## Integration Points
- Integrated into libarchive's generic write pipeline through format callback registration.
- Consumes passphrases indirectly through `__archive_write_get_passphrase`, so it depends on `archive_write_set_passphrase.c` for encryption workflows.
- Uses the archive option dispatcher so callers can configure ZIP behavior with generic option APIs.
- Emits archive bytes only through `__archive_write_output`, keeping filter chains and destination handling outside this file.
- Central-directory metadata created here must match the expectations of libarchive's ZIP reader and external ZIP tooling, especially around Zip64, data descriptors, and AES extra fields.

## Risks
- ZIP behavior branches heavily on build flags, entry size knowledge, encryption mode, and chosen compressor, so feature-combination coverage is important.
- Central-directory fields are initially written before final sizes are known and later patched in memory; mistakes here would yield archives that stream fine but close incorrectly.
- `fakecrc32` deliberately breaks archive integrity for tests, so accidental production use would create invalid archives.
- The shared output buffer is reused across compression and encryption paths; any backend that writes less or more than expected risks accounting bugs.
- Zip64 avoidance is enforced early; archives exceeding 4 GiB or files near the 32-bit limit can fail unexpectedly if callers force `zip64` off.
- AES handling differs between AE-1 and AE-2 semantics for CRC emission; interoperability bugs would surface only with encrypted readers.
- `archive_write_zip_free` leaves a TODO for freeing `opt_sconv` and `sconv_default`, indicating a probable resource-management gap.

## Test/Build Signals
- Build signals are the compression/encryption feature macros: `HAVE_ZLIB_H`, `HAVE_BZLIB_H`, `HAVE_ZSTD_H`, `HAVE_LZMA_H`, and the crypto helpers required for AES/PBKDF2.
- Option validation paths expose straightforward tests for unsupported algorithms, bad thread counts, invalid compression levels, and unknown encryption names.
- Zip64 behavior has explicit thresholds (`ZIP_4GB_MAX`, `ZIP_4GB_MAX_UNCOMPRESSED`) that should be exercised both with forced-on and forced-off modes.
- Header flags for UTF-8 names, deflate speed hints, LZMA EOPM, encryption, and length-at-end are all deterministic outputs suitable for binary golden tests.
- Successful close writes either just EOCD or Zip64 EOCD plus locator plus EOCD, which gives a clear observable signal for integration tests.
