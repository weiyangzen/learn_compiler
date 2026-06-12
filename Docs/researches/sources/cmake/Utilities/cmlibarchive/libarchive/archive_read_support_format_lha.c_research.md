# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_lha.c

## Purpose
This file implements libarchive's LHA/LZH reader. It recognizes classic LHa archives, handles self-extracting executables by skipping the prepended stub, parses header levels 0 through 3 plus many extended headers, converts archived names from multiple encodings, and reads entry data either as raw bytes or through an internal LZHUF decompressor for `-lh5-`, `-lh6-`, and `-lh7-`.

## Important APIs/data structures
- Top-level callbacks:
  - `archive_read_support_format_lha`
  - `archive_read_format_lha_bid`
  - `archive_read_format_lha_options`
  - `archive_read_format_lha_read_header`
  - `archive_read_format_lha_read_data`
  - `archive_read_format_lha_read_data_skip`
  - `archive_read_format_lha_cleanup`
- Core parser state:
  - `struct lha`: per-entry and per-reader state. Tracks header level, method, compressed/original sizes, timestamps, UID/GID/mode, string conversion objects, path components, CRC state, entry read offsets, and decompression progress flags.
  - `struct lzh_stream`: streaming adapter between libarchive's input buffers and the decoder.
  - `struct lzh_dec`: internal LZHUF decoder state, including bit-reader cache, sliding window, block state machine, and Huffman tables.
  - `struct huffman`: reusable Huffman decode table/tree backing both literal and position tables.
- Key helpers:
  - Format probing and SFX support: `lha_check_header_format`, `lha_skip_sfx`
  - Header decoding: `lha_read_file_header_0/1/2/3`, `lha_read_file_extended_header`
  - Path normalization: `lha_replace_path_separator`, `lha_parse_linkname`
  - Data paths: `lha_read_data_none`, `lha_read_data_lzh`
  - CRC helpers: `lha_crc16_init`, `lha_crc16`, `lha_calcsum`
  - Decoder internals: `lzh_decode_init`, `lzh_decode`, `lzh_read_blocks`, `lzh_decode_blocks`, `lzh_make_huffman_table`

## Control flow
Registration allocates `struct lha`, initializes a working wide-string buffer, and registers the format.

The bid callback first checks for a valid LHA header at offset zero using `lha_check_header_format`. If it fails but the stream starts with `MZ`, it scans forward through the first part of the file looking for a later LHA header so that self-extracting archives still bid positively.

`archive_read_format_lha_read_header` resets per-entry state, treats a leading `MZ` before the first header as an SFX stub to skip, then validates the current header signature. It derives the compression method, directory flag, and "compressed vs raw" behavior from the method string.

Header parsing is split by format level:
- level 0: fixed-size DOS-era header plus optional UNIX extension block and checksum validation;
- level 1: header plus chained extended headers, with compressed size adjusted after subtracting header-chain bytes;
- level 2: 16-bit header size, CRC-covered extended headers, and optional padding;
- level 3: 32-bit header size, CRC-covered extended headers, and a hard cap against absurdly large headers.

`lha_read_file_extended_header` is the main metadata expansion routine. It walks linked extended-header records and interprets many IDs, including:
- CRC header,
- filename and directory name,
- UTF-16 filename and directory variants,
- DOS attributes,
- NTFS-style timestamps,
- 64-bit file sizes,
- codepage declarations,
- UNIX mode, uid/gid, uname/gname, mtime,
- OS/2 and newer attribute blocks.

After metadata parsing, `archive_read_format_lha_read_header` converts directory and filename components to Unicode, merges them into one pathname, optionally splits symlink targets from the pathname for UNIX-style symlink entries, fixes DOS `\` separators for level-0 headers, and populates the `archive_entry`.

Data reads then follow one of two paths:
- `lha_read_data_none` exposes raw bytes directly, updates entry CRC, and finishes when compressed bytes are exhausted.
- `lha_read_data_lzh` lazily initializes the decoder, feeds it libarchive input buffers, and returns decompressed output slices while separately tracking how many compressed bytes were actually consumed.

The LZH decoder is an explicit state machine. `lzh_read_blocks` reads block headers plus dynamic Huffman code-length tables for literals and positions. `lzh_decode_blocks` then alternates between literal emission and back-reference copy operations into a sliding window buffer. Output is returned by referencing that window directly.

Entry finalization happens through `lha_end_of_entry`, which checks the computed data CRC against the archived CRC and downgrades completion to `ARCHIVE_WARN` on mismatch. Cleanup frees decoder state, string buffers, and the format object.

## Dependencies
- Standard/platform headers: `errno.h`, `limits.h`, `stdlib.h`, `string.h`.
- Libarchive internals:
  - `archive_time_private.h` for DOS/NTFS timestamp conversion helpers,
  - `archive_endian.h` for endian-safe field decoding,
  - `archive_entry_locale.h` and archive string/mstring APIs for charset conversion,
  - `archive_read_private.h` for streaming lookahead/consume.
- Reader integration uses:
  - `archive_string_conversion_from_charset`,
  - `archive_mstring_*` conversion helpers,
  - `archive_entry_*` setters for final metadata.

## Integration points
- Supports the `hdrcharset` option so callers can override header decoding charset when no stronger in-band signal exists.
- Emits `ARCHIVE_FORMAT_LHA` and human-readable format name `"lha"`.
- Handles both archive metadata and content validation, so downstream libarchive consumers see normalized entries and possibly warnings for unsupported compression or CRC mismatches.
- Skips self-extracting stubs transparently, which matters for tools that hand arbitrary `.exe`-wrapped LHA payloads to the generic reader.

## Risks
- Header parsing spans four historical formats plus many extended-header variants. Size-accounting bugs here would corrupt both metadata and subsequent data alignment.
- Charset behavior is layered: user option, extended-header codepage, UTF-16-specific overrides, and separate conversions for directory and filename. Misordered precedence would produce wrong paths or conversion failures.
- `lha_read_data_lzh` only supports a subset of LZH methods. Unsupported methods return `ARCHIVE_WARN` and skip data, which is a compatibility tradeoff that higher-level callers must tolerate.
- Decoder correctness depends on a nontrivial bitstream/Huffman state machine. Edge cases near end-of-input rely on the caller passing the `last` flag correctly when remaining compressed bytes are exhausted.
- CRC handling occurs at both header and data levels, with some compile-time behavior around header CRC failure (`DONT_FAIL_ON_CRC_ERROR`). That can change failure severity across builds.
- Level-0 and legacy archives may contain DOS path separators or ambiguous symlink encoding, so path normalization is necessarily heuristic.

## Test/build signals
- The file is self-contained from a decompression standpoint; no external compression library is required for LZH methods.
- Build behavior changes through compile-time macros such as `DONT_FAIL_ON_CRC_ERROR` and platform charset/stat support in the shared libarchive layer.
- Good tests should cover:
  - direct LHA headers and self-extracting `MZ` stubs,
  - header levels 0, 1, 2, and 3,
  - extended headers for UTF-16 names, directory names, codepages, timestamps, large sizes, and UNIX metadata,
  - symlink extraction from path payloads,
  - raw methods like `lh0`/`lz4`,
  - decoded methods `lh5`/`lh6`/`lh7`,
  - unsupported methods producing `ARCHIVE_WARN`,
  - header checksum/CRC failures and data CRC mismatch warnings,
  - truncated header/body error paths.
