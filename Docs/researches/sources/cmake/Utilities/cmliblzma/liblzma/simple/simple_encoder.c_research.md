# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_encoder.c

## Purpose
Encodes the optional BCJ/simple filter property block, which consists solely of the non-default `start_offset`.

## Important APIs/data structures
- `lzma_simple_props_size(uint32_t *size, const void *options)`
- `lzma_simple_props_encode(const void *options, uint8_t *out)`
- Uses `lzma_options_bcj`.

## Control flow
`lzma_simple_props_size()` reports zero bytes when there is no options object or the `start_offset` is zero; otherwise it reports four bytes. `lzma_simple_props_encode()` mirrors that logic and only writes the little-endian `start_offset` when a non-zero value is present.

## Dependencies
- Includes `simple_encoder.h`.
- Uses `write32le()`.

## Integration points
- Paired with `simple_decoder.c` to preserve the property contract across encode/decode.
- Used by raw encoder setup when serializing BCJ/simple filter options.

## Risks
- Callers must respect the size-reporting function before calling the encoder, since zero-sized properties intentionally produce no output.

## Test/build signals
- Runtime signal: both functions always return `LZMA_OK`; invalidity is deferred to later alignment checks during coder initialization.
- Build signal: the property format is intentionally tiny and fixed-width.
