# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_flags_encoder.c

## Purpose
Serializes `.xz` Stream Header and Stream Footer records from `lzma_stream_flags` structures, including framing magic and CRC32.

## Important APIs/Data Structures
- `lzma_stream_header_encode()`: writes header magic, 2-byte flags, and CRC32.
- `lzma_stream_footer_encode()`: writes CRC32, encoded Backward Size, 2-byte flags, and footer magic.
- `stream_flags_encode()`: local helper that serializes the 2-byte flag field and validates the check ID.

## Control Flow
Header encoding validates `version == 0`, copies the magic prefix, writes the flags, computes CRC32 over the flags, and stores it in little-endian form. Footer encoding also validates `version == 0`, checks that `backward_size` is format-valid, serializes `(backward_size / 4 - 1)`, writes flags, computes CRC32 over the footer payload, and appends footer magic.

## Dependencies
Depends on `stream_flags_common.h` for magic arrays and `is_backward_size_valid()`. Uses shared CRC32 and little-endian write helpers from liblzma common code.

## Integration Points
Used by stream encoders once the Index size is known. The footer encoder bridges the Index encoder and outer Stream framing by embedding `lzma_index_size()` into `backward_size`.

## Risks
The code assumes callers already selected a supported check and a valid version. Invalid `backward_size` is treated as programmer error, which means upstream code must never expose unchecked Index sizes here.

## Test/Build Signals
The `assert()` size checks document the exact wire layout relative to `LZMA_STREAM_HEADER_SIZE`. Round-trip tests with `stream_flags_decoder.c` are the main behavioral signal.
