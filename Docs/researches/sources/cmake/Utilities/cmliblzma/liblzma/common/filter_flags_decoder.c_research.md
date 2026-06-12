# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_flags_decoder.c

## Purpose
Decodes an `.xz` Filter Flags field into an `lzma_filter` object, including its property blob.

## Important APIs/Data Structures
- `lzma_filter_flags_decode()`: reads filter ID, property-size VLI, and property bytes into an `lzma_filter`.
- `lzma_filter`: receives the decoded `id` and allocated `options`.

## Control Flow
The function nulls `filter->options` up front for safe cleanup, decodes the filter ID and rejects reserved IDs, decodes the property-size VLI, bounds-checks the property payload, and then delegates property parsing to `lzma_properties_decode()`. Input position is advanced past the serialized property bytes regardless of which specific property decoder is used.

## Dependencies
Depends on `filter_decoder.h`, `lzma_vli_decode()`, and the property-decoding machinery in `filter_decoder.c`.

## Integration Points
This is used when parsing Block Headers or any serialized filter description encoded with the corresponding flags encoder.

## Risks
Ownership of `filter->options` transfers to the caller after a successful decode, so cleanup discipline matters. Reserved IDs are treated as data corruption, while unsupported but syntactically valid IDs are handled deeper via `lzma_properties_decode()`.

## Test/Build Signals
The file is small and deterministic; malformed VLI encodings, overlong property blobs, and unsupported property payloads are the primary observable paths.
