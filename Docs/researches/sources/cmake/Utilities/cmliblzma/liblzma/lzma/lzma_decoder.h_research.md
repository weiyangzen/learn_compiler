# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_decoder.h

## Purpose
Declares the public and semi-internal LZMA decoder entry points used to initialize raw LZMA decoding, decode property bytes, and estimate decoder memory use.

## Important APIs/data structures
- `lzma_lzma_decoder_init(lzma_next_coder*, const lzma_allocator*, const lzma_filter_info*)`: filter-chain initializer.
- `lzma_lzma_decoder_memusage(const void*)`: validated memory-usage estimator.
- `lzma_lzma_props_decode(void**, const lzma_allocator*, const uint8_t*, size_t)`: parses five-byte LZMA properties into allocated `lzma_options_lzma`.
- `lzma_lzma_lclppb_decode(lzma_options_lzma*, uint8_t)`: decodes the packed `lc/lp/pb` byte.
- Conditional LZ-layer APIs when `LZMA_LZ_DECODER_H` is visible:
  - `lzma_lzma_decoder_create(...)`
  - `lzma_lzma_decoder_memusage_nocheck(...)`

## Control flow
This header does not implement behavior, but it defines the initialization path expected by callers: property bytes are decoded into options, memory usage can be queried before allocation, and the filter-layer initializer or lower-level LZ creator are then used to attach the decoder into liblzma’s coder chain.

## Dependencies
- Includes `common.h`.
- Depends on liblzma core types such as `lzma_next_coder`, `lzma_allocator`, `lzma_filter_info`, `lzma_options_lzma`, `lzma_lz_decoder`, and `lzma_lz_options`.

## Integration points
- Included by decoder implementation files and by higher-level raw/stream decoder code that needs to register an LZMA filter.
- The conditional declarations allow the same header to serve both public filter setup and internal LZMA1/LZMA2 decoder construction.

## Risks
- The split between always-available declarations and `#ifdef LZMA_LZ_DECODER_H` declarations means inclusion order matters for internal users.
- Callers must respect the property-size contract and the expectation that `lzma_lzma_lclppb_decode()` reports errors as a boolean instead of an `lzma_ret`.

## Test/build signals
- Build signal: header guard `LZMA_LZMA_DECODER_H` and optional `LZMA_LZ_DECODER_H` gate different API surfaces.
- Runtime-related signal: the API shape makes validation explicit through `memusage()` vs. `memusage_nocheck()` and through property-decoder return codes.
