# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/stream_flags.h

## Purpose
This header models `.xz` Stream Header and Stream Footer metadata and provides encode/decode helpers for those fixed-size records.

## Important APIs/data structures
The constant `LZMA_STREAM_HEADER_SIZE` fixes both header and footer size at 12 bytes. The main struct is `lzma_stream_flags`, which includes `version`, `backward_size`, `check`, and reserved ABI space. The exported functions are `lzma_stream_header_encode`, `lzma_stream_footer_encode`, `lzma_stream_header_decode`, `lzma_stream_footer_decode`, and `lzma_stream_flags_compare`.

## Control flow
Encoding is direct: populate `lzma_stream_flags` and write 12 bytes. Decoding is also single-step, but with important postconditions: header decode always sets `backward_size` to `LZMA_VLI_UNKNOWN`, while footer decode fills the real backward size. The compare helper is intended to reconcile the two decoded views.

## Dependencies
This file depends on `lzma_vli`, `lzma_check`, and reserved enum/boolean types from the shared API base.

## Integration points
`index.h` uses stream flags to annotate the last stream in an `lzma_index`, especially for integrity-check identification during random-access or metadata analysis. `container.h` decoders conceptually consume these records when parsing `.xz` streams.

## Risks
Versioning and error classification are the main concerns. A future nonzero version can be structurally valid yet unsupported by an application. The comments also note that `LZMA_FORMAT_ERROR` from later streams can really mean corruption, not unknown format, so callers need context-sensitive reporting.

## Test/build signals
Signals include header/footer encode-decode round-trips, compare behavior with unknown versus known backward size, and CRC-driven distinction between format and data errors. Version-zero assumptions should remain stable.
