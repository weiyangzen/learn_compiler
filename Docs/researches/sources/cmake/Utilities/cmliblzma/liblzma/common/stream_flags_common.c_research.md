# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_flags_common.c

## Purpose
Holds shared constants and comparison logic for `.xz` Stream Header/Footer flags. Its main job is to compare decoded header/footer metadata safely.

## Important APIs/Data Structures
- `lzma_header_magic` / `lzma_footer_magic`: canonical byte sequences for `.xz` stream framing.
- `lzma_stream_flags_compare()`: compares two `lzma_stream_flags` structures with version, check type, and optional backward-size validation.

## Control Flow
`lzma_stream_flags_compare()` first rejects unsupported structure versions, then validates check IDs, compares `check`, and finally compares `backward_size` only if both sides know it. Backward-size validation delegates to the inline helper from the header.

## Dependencies
Depends on `stream_flags_common.h` and through it `common.h` for `lzma_stream_flags`, constants, and error codes.

## Integration Points
Decoder-side code uses this after parsing headers and footers to ensure a stream’s framing metadata is self-consistent. Encoder-side code uses the magic arrays when serializing Stream Header/Footer bytes.

## Risks
This file deliberately treats unknown versions as `LZMA_OPTIONS_ERROR` and malformed known-version fields as programmer/data errors. If callers compare structures with `LZMA_VLI_UNKNOWN` backward sizes, equality becomes partial by design.

## Test/Build Signals
The magic arrays are link-visible hidden symbols used by the encoder/decoder units. The function’s behavior is assertion-free and driven entirely by liblzma error-code conventions, so interoperability tests around header/footer mismatch cases are the best signal.
