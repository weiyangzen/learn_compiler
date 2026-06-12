# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_decoder.c

## Purpose
Maps filter IDs to decoder implementations, exposes raw decoder setup, and decodes filter property blobs into filter-specific option structures.

## Important APIs/Data Structures
- `lzma_filter_decoder`: registry entry with `id`, `init`, `memusage`, and `props_decode`.
- `decoders[]`: compile-time table binding supported filter IDs to codec-specific decoder functions.
- `lzma_raw_decoder_init()`, `lzma_raw_decoder()`, `lzma_raw_decoder_memusage()`: internal/public raw decoding entry points.
- `lzma_properties_decode()`: decodes a serialized filter-properties field into `filter->options`.

## Control Flow
Lookup is table-driven via `decoder_find()`. `lzma_raw_decoder_init()` delegates chain assembly to `lzma_raw_coder_init()` in common code without reordering the chain. The stream-style wrapper installs the coder on `lzma_stream` and enables `RUN` and `FINISH`. Property decoding resets `filter->options` to `NULL`, resolves the filter ID, and either accepts zero-length properties for codecs with no property decoder or delegates to the codec-specific `props_decode()` callback.

## Dependencies
Depends on `filter_common.h` plus concrete codec headers such as `lzma_decoder.h`, `lzma2_decoder.h`, `simple_decoder.h`, and `delta_decoder.h`.

## Integration Points
This file is the decoder-side counterpart to `filter_encoder.c`. It is used by raw decoding, Block Header property parsing, and Filter Flags decoding.

## Risks
Supported filters are build-dependent, so the same Filter ID may decode on one build and fail with `LZMA_OPTIONS_ERROR` on another. Property decoding allocates option objects on behalf of callers, so misuse is mostly about ownership: consumers must free `filter->options` through the appropriate liblzma helper path.

## Test/Build Signals
The registry is entirely guarded by `HAVE_DECODER_*` feature macros, and the public support probe `lzma_filter_decoder_is_supported()` exposes that build matrix at runtime. Error translation distinguishes unsupported IDs from malformed property data.
