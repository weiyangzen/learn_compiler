# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_7zip.c

## Purpose
This file is the full 7-Zip reader for libarchive. It handles bidding on raw and self-extracting 7z files, parsing plain or encoded headers, mapping stream/folder/file metadata into archive entries, and decoding payloads through multiple codecs and branch-conversion filters.

## Important APIs and data structures
- `archive_read_support_format_7zip(...)`: allocates `struct _7zip` and registers callbacks plus encryption capability probes.
- `archive_read_format_7zip_bid(...)`: recognizes the 7z signature directly or searches PE/ELF SFX containers for an embedded header.
- `archive_read_format_7zip_read_header(...)`: lazily slurps the central directory/header structures, then exposes one `_7zip_entry` at a time.
- `archive_read_format_7zip_read_data(...)` / `..._read_data_skip(...)`: stream or skip entry bytes while maintaining decompressor and CRC state.
- `archive_read_format_7zip_cleanup(...)`: releases stream metadata, entry tables, decompressor state, and temporary buffers.

Key file-local structures:
- `struct _7z_stream_info`, `struct _7z_pack_info`, `struct _7z_coders_info`, `struct _7z_substream_info`: represent packed streams, folders/coders, and unpacked substreams from the 7z metadata model.
- `struct _7z_folder`: one decompression pipeline, including coders, bind pairs, packed streams, unpack sizes, digest info, and skipped-byte optimization state.
- `struct _7zip_entry`: file metadata materialized from `FilesInfo` records, including UTF-16 name slices, timestamps, attributes, folder/substream indexes, and mode/CRC flags.
- `struct _7zip`: top-level reader state for header parsing, entry iteration, current folder/pack stream, codec controllers, BCJ/BCJ2 scratch space, buffers, string conversion, and encryption status.

Major helper groups:
- Header parsing: `slurp_central_directory`, `read_Header`, `read_StreamsInfo`, `read_CodersInfo`, `read_Folder`, `read_SubStreamsInfo`, `read_Times`, `parse_7zip_uint64`.
- Streaming/decode setup: `setup_decode_folder`, `seek_pack`, `read_stream`, `extract_pack_stream`, `get_uncompressed_data`.
- Codec layer: `init_decompression`, `decompress`, `free_decompression`.
- Filters: x86/ARM/ARM64/SPARC/PowerPC converters and `Bcj2_Decode`.
- SFX probing: `find_pe_overlay`, `find_elf_data_sec`, `skip_sfx`, `check_7zip_header_in_sfx`.

## Control flow
1. Registration advertises encrypted data/metadata capabilities and installs the standard bidder/header/data/skip/cleanup callbacks.
2. Bid path:
   - returns a strong bid on the raw 7z signature,
   - otherwise, for `MZ` or ELF files, searches likely overlay/data regions for an embedded 7z start header,
   - avoids expensive seeks if another bidder already exceeded a threshold.
3. First header read triggers `slurp_central_directory`:
   - optionally skips an SFX stub,
   - validates the start-header CRC,
   - reads the next-header location and size,
   - if the header is encoded, parses temporary stream metadata, sets up a decode folder, decodes the encoded header, and then parses the real header,
   - builds folder, stream, substream, name, time, attribute, and entry tables.
4. `archive_read_format_7zip_read_header` then:
   - iterates `_7zip_entry` records,
   - converts UTF-16LE names to the current locale,
   - sets timestamps, mode, size, file flags, and encryption markers,
   - eagerly reads symlink payloads because 7z stores the link target in file contents.
5. `archive_read_format_7zip_read_data` uses `read_stream`, which:
   - manages folder transitions and pack-stream seeking,
   - fills or reuses an uncompressed buffer,
   - drives codec decompression plus BCJ/BCJ2 post-processing,
   - verifies per-entry CRCs when available.
6. Skip can either record deferred skipped bytes before a folder is entered or actively drain/decode the current stream once decompression is underway.

## Dependencies
- Internal headers: `archive.h`, `archive_entry.h`, `archive_entry_locale.h`, `archive_ppmd7_private.h`, `archive_private.h`, `archive_read_private.h`, `archive_time_private.h`, `archive_endian.h`.
- Optional external codec libraries:
  - `HAVE_LZMA_H` for LZMA/LZMA2,
  - `HAVE_BZLIB_H` for BZip2,
  - `HAVE_ZLIB_H` for Deflate and CRC32 fallback differences,
  - `HAVE_ZSTD_H` for Zstandard.
- Embedded/internal helpers for PPMd and architecture-specific BCJ translations.
- Strong dependence on seek-capable libarchive core primitives for encoded headers, SFX probing, and pack-stream positioning.

## Integration points
- The reader uses libarchive's format registration model but also implements `capabilities` and `has_encrypted_entries` hooks, which higher layers can query without fully extracting data.
- Entry metadata is derived from 7z's folder/substream model, so correct mapping between `FilesInfo` and `StreamsInfo` is central to interoperability.
- Pathname conversion is explicitly UTF-16LE-based, which is a distinct integration path from many other formats.
- Encryption detection is surfaced into `archive_entry_set_is_data_encrypted` / `...metadata_encrypted`, but encrypted content itself is not decoded.
- Build-time codec availability directly affects runtime behavior on a per-entry/per-folder basis.

## Risks
- This is a large, stateful parser/decompressor with many moving parts: encoded headers, nested folder graphs, BCJ2 multi-stream handling, and optional codecs all increase defect surface.
- Encrypted folders are detected but unsupported, so some archives are readable only up to metadata inspection before failing on content.
- The implementation relies on seeking for several flows; non-seekable inputs are more likely to expose edge cases, especially for SFX archives and pack-stream repositioning.
- Even with size guards such as `UMAX_ENTRY`, valid-but-large metadata can still trigger substantial allocations for entries, names, and BCJ2 substreams.
- CRC behavior differs by stage and compile flags: some mismatches are warnings, some are fatal, and `DONT_FAIL_ON_CRC_ERROR` can relax corruption handling.

## Test/build signals
- Codec feature macros are the primary build signals. Missing libraries do not disable the whole format; they cause runtime failure only when an archive uses the unavailable codec/filter combination.
- High-value coverage should include:
  - plain 7z and PE/ELF SFX variants,
  - encoded headers,
  - COPY/LZMA/LZMA2/BZip2/Deflate/Zstd/PPMd payloads where supported,
  - BCJ and BCJ2 filtered content,
  - UTF-16 names, directories, symlinks, timestamps, and Windows attributes,
  - encrypted folders and CRC mismatch cases.
- The file contains explicit corruption signals for malformed headers, truncated streams, unsupported filters/codecs, impossible folder graphs, and digest mismatches.
