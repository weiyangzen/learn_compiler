# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_cab.c

## Purpose
This file implements Cabinet (`.cab`) archive reading, including SFX detection, CAB header/table parsing, CFDATA block management, pathname decoding, and decompression for uncompressed data, MSZIP/deflate, and LZX-compressed folders.

## Important APIs and data structures
- `archive_read_support_format_cab(...)`: allocates `struct cab`, initializes workspace, and registers callbacks.
- `archive_read_format_cab_bid(...)`: recognizes `MSCF\0\0\0\0` directly or scans PE self-extractors for it.
- `archive_read_format_cab_options(...)`: supports `hdrcharset`.
- `archive_read_format_cab_read_header(...)`: lazily parses the full cabinet metadata and exposes one `CFFILE` at a time.
- `archive_read_format_cab_read_data(...)` / `..._skip(...)`: stream entry data or skip it while preserving decompressor state across blocks.
- `archive_read_format_cab_cleanup(...)`: frees folder/file tables, zlib/LZX state, buffers, and string workspaces.

Important file-local structures:
- `struct cfheader`: cabinet-level metadata, counts, flags, folder/file arrays.
- `struct cffolder`: compression method, CFDATA location/count, per-folder decompression state.
- `struct cffile`: per-entry size, folder mapping, DOS timestamp, attributes, pathname.
- `struct cfdata`: one compressed data block, including sizes, checksum bookkeeping, memory image, and per-block consumption state.
- `struct cab`: top-level streaming state for current entry, current folder/block, conversions, uncompressed buffer, and decompressor instances.
- `struct lzx_dec`, `struct lzx_stream`, `struct huffman`: full in-file LZX decoder implementation.

Key helper families:
- Header parsing: `cab_skip_sfx`, `cab_read_header`, `cab_dos_time`.
- CFDATA handling: `cab_next_cfdata`, `cab_read_ahead_cfdata_*`, `cab_consume_cfdata`, `cab_minimum_consume_cfdata`.
- Integrity: `cab_checksum_update`, `cab_checksum_finish`.
- LZX internals: `lzx_decode_init`, `lzx_decode`, Huffman builders, x86 translation reversal.

## Control flow
1. Registration installs bid/options/header/data/skip/cleanup callbacks.
2. Bid path:
   - returns `64` for a direct CAB signature,
   - otherwise scans up to 128 KiB inside an `MZ` executable for an embedded CAB header.
3. First header read triggers `cab_read_header`, which:
   - optionally skips an SFX stub,
   - parses `CFHEADER`,
   - allocates and validates all `CFFOLDER` records,
   - seeks to and parses all `CFFILE` records,
   - rejects inconsistent offsets/sizes and warns on multivolume cabinets.
4. Each exposed entry selects its folder, chooses a pathname conversion (`UTF-8`, explicit `hdrcharset`, or default), normalizes path separators, sets size/mode/mtime, and formats the archive name as `CAB <major>.<minor> (<compression>)`.
5. Data reads operate through CFDATA blocks:
   - `cab_next_cfdata` loads the next block header and validates block sizes.
   - `cab_read_ahead_cfdata` dispatches to none/MSZIP/LZX handlers.
   - MSZIP uses zlib with the `CK` block signature and dictionary carry-over between CFDATA blocks in the same folder.
   - LZX uses the embedded decoder and also preserves folder-local state across blocks.
6. Skip logic cannot simply jump over compressed data; it often has to decompress blocks to preserve the rolling dictionary for later files in the same folder.
7. Cleanup tears down both generic CAB state and compression-specific state.

## Dependencies
- Internal headers: `archive.h`, `archive_entry.h`, `archive_entry_locale.h`, `archive_private.h`, `archive_read_private.h`, `archive_endian.h`.
- Optional external dependency: zlib via `HAVE_ZLIB_H` for MSZIP support.
- Standard-library services: `mktime`, memory allocation, string handling.
- Heavy reliance on libarchive read-core helpers for look-ahead, consume, and format registration.

## Integration points
- CAB folders are decompression domains: later files in the same folder depend on earlier CFDATA history, so skip/read behavior must preserve decompressor context.
- Pathname conversion integrates with libarchive string-conversion machinery and can surface `ARCHIVE_WARN` when conversion fails.
- Multivolume cabinets are detected in header parsing, but split-file reads later fail explicitly because the implementation cannot reconstruct missing prior/next-volume data.
- The reader exposes compression type in `archive_format_name`, which makes runtime diagnostics more specific.

## Risks
- The state machine is complex: folder selection, CFDATA consumption, checksum accounting, and rolling decompressor dictionaries must stay synchronized.
- Split multivolume files are not restorable; callers can see a warning during header parse and hard failure on actual data access.
- MSZIP support is build-dependent. Without zlib, CABs using that method fail at runtime.
- LZX is a large custom decoder embedded in this file, which expands the bug surface for malformed input and edge-case block transitions.
- Checksum enforcement is conditional on `DONT_FAIL_ON_CRC_ERROR`; build flags can change corruption behavior from fatal to permissive.

## Test/build signals
- `HAVE_ZLIB_H` is the main compile-time feature gate; it decides whether MSZIP is functional or always fatal at runtime.
- Useful coverage targets:
  - direct CAB vs SFX CAB detection,
  - uncompressed, MSZIP, and LZX folders,
  - UTF-8 vs non-UTF pathnames,
  - cross-file folder reuse,
  - malformed CFDATA checksum/size cases.
- Strong build/runtime signals in this file include explicit errors for unsupported compression, invalid offsets, truncated headers/data, missing MSZIP signatures, and multivolume limitations.
