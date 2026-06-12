# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_encoder.c

## Purpose
Maps filter IDs to encoder implementations and property encoders, exposes raw encoder setup, and supports filter-chain updates and memory/block-size estimation.

## Important APIs/Data Structures
- `lzma_filter_encoder`: registry entry with `id`, `init`, `memusage`, `block_size`, property-size callbacks, and `props_encode`.
- `encoders[]`: compile-time table of supported encoder-side filters.
- `lzma_filters_update()`: pushes a validated replacement filter chain into an already-initialized encoder.
- `lzma_raw_encoder_init()`, `lzma_raw_encoder()`, `lzma_raw_encoder_memusage()`, `lzma_mt_block_size()`, `lzma_properties_size()`, `lzma_properties_encode()`.

## Control Flow
Registry lookup is performed by `encoder_find()`. Raw encoder initialization delegates to `lzma_raw_coder_init()` with encoder ordering semantics, meaning the common helper reverses the chain before building it. `lzma_filters_update()` validates the new chain via memory-usage calculation, builds a reversed copy alongside the caller-visible order, and hands both to `next.update()`. Property-size and property-encode helpers resolve the filter entry and use either fixed property sizes or filter-specific callbacks.

## Dependencies
Depends on `filter_common.h` and concrete encoder headers such as `lzma_encoder.h`, `lzma2_encoder.h`, `simple_encoder.h`, and `delta_encoder.h`.

## Integration Points
This file backs raw encoding, Block/Header property serialization, Filter Flags encoding, and multithreaded encoder heuristics via `lzma_mt_block_size()`.

## Risks
Encoder update logic must keep the normal-order and reversed-order chains consistent; a mismatch would corrupt downstream encoder state. Property-size handling mixes fixed and dynamic schemes, so a registry mistake can break both serialization and length-prefix generation. Unsupported filters intentionally surface differently depending on context: options/property helpers sometimes return `LZMA_OPTIONS_ERROR`, sometimes `LZMA_PROG_ERROR`.

## Test/Build Signals
The registry is feature-macro driven, and the public `lzma_filter_encoder_is_supported()` exposes that build-time support matrix. Assertions and explicit status normalization document the expected contracts of downstream encoders.
