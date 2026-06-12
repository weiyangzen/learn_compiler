# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_flags_decoder.c

## Purpose
Decodes `.xz` Stream Header and Stream Footer records into `lzma_stream_flags` structures, validating magic bytes, reserved bits, and checksums.

## Important APIs/Data Structures
- `lzma_stream_header_decode()`: parses header magic, stream flags, and CRC32.
- `lzma_stream_footer_decode()`: parses footer CRC32, Backward Size, stream flags, and footer magic.
- `stream_flags_decode()`: local helper that decodes the 2-byte flags field and checks reserved bits.

## Control Flow
Header decoding checks magic first, then verifies CRC32, then parses the flags and marks `backward_size` unknown so callers can compare header vs footer later. Footer decoding checks trailing magic, validates CRC32 over the footer payload, decodes flags, then reconstructs the stored Backward Size with the format’s `(value + 1) * 4` rule.

## Dependencies
Depends on `stream_flags_common.h` for magic constants and flag validation helpers, plus shared helpers like `lzma_crc32()` and `read32le()`.

## Integration Points
Feeds `lzma_stream_flags_compare()` and higher-level stream decoders that need format-level metadata before Index parsing. The decoded `check` field tells the rest of liblzma which integrity check algorithm to expect for Blocks.

## Risks
CRC handling is intentionally weakened under `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, so behavior differs between fuzz builds and production builds. Reserved-bit and magic checks are strict, and callers must remember that header decoding cannot know the final Backward Size yet.

## Test/Build Signals
This file is exercised indirectly by any `.xz` stream-header/footer parsing tests. It depends on endian helpers and CRC support being present. The split between `LZMA_FORMAT_ERROR`, `LZMA_DATA_ERROR`, and `LZMA_OPTIONS_ERROR` is a key behavioral signal for tests.
