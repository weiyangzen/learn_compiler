# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/filter.h

## Purpose
This header defines the generic filter-chain model shared by raw, block, and container processing. It covers filter capability checks, chain copying/freeing, raw encode/decode entry points, filter property serialization, and string conversion helpers.

## Important APIs/data structures
The base struct is `lzma_filter` with fields `id` and `options`, and chains are terminated by `id = LZMA_VLI_UNKNOWN`. `LZMA_FILTERS_MAX` caps chain length. Important functions include `lzma_filter_encoder_is_supported`, `lzma_filter_decoder_is_supported`, `lzma_filters_copy`, `lzma_filters_free`, `lzma_raw_encoder`, `lzma_raw_decoder`, `lzma_filters_update`, raw buffer helpers, property and filter-flag encode/decode helpers, and string utilities like `lzma_str_to_filters`.

## Control flow
The typical flow is: assemble a terminated filter array, optionally estimate memory, initialize raw or higher-level coders, and later free copied option storage with `lzma_filters_free`. Serialization helpers let callers encode individual filter properties or full filter flags into custom container formats.

## Dependencies
This file depends on `lzma_vli`, `lzma_ret`, `lzma_stream`, and `lzma_allocator`. Filter IDs and option structs come from neighboring headers such as `bcj.h`, `delta.h`, and `lzma12.h`.

## Integration points
`block.h` and `container.h` both rely on this filter-chain representation. `lzma12.h` provides the most important option struct for the common `LZMA_FILTER_LZMA2` case.

## Risks
The chain terminator and buffer sizing rules are easy failure points. Unsupported IDs with non-NULL options can turn copy/decode operations into `LZMA_OPTIONS_ERROR`, and filter updates are only legal at specific encoder barriers. Property encoders intentionally do limited validation, so “serializable” does not guarantee “usable for actual encoding.”

## Test/build signals
Coverage should include chain copy/free ownership, raw round-trips, property/flag encode-decode symmetry, mid-stream filter updates where supported, and parser/formatter behavior for string conversions. Versioned behavior notes in comments also matter for regression testing.
