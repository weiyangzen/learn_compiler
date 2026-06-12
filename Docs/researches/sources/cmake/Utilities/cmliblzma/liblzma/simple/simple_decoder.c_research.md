# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_decoder.c

## Purpose
Decodes optional property bytes for simple/BCJ filters, specifically the `start_offset` used to align branch-address normalization.

## Important APIs/data structures
- Exported API: `lzma_simple_props_decode(void **options, const lzma_allocator *allocator, const uint8_t *props, size_t props_size)`.
- Uses `lzma_options_bcj`.

## Control flow
If no property bytes are supplied, the function returns success with no options. If the size is not exactly four bytes, it returns `LZMA_OPTIONS_ERROR`. Otherwise it allocates `lzma_options_bcj`, decodes `start_offset` from little endian, and keeps the allocation only if the value is non-zero. Zero is treated as the default and the temporary structure is freed instead of being returned.

## Dependencies
- Includes `simple_decoder.h`.
- Uses allocator helpers and `read32le()`.

## Integration points
- Called by higher-level raw/simple decoder setup when parsing filter properties from a stream or container.
- The returned options are consumed later by `lzma_simple_coder_init()`, which validates alignment.

## Risks
- The “zero offset means no options object” convention is compact but easy for callers to miss if they assume options are always allocated on success.

## Test/build signals
- Runtime signal: returns `LZMA_OK`, `LZMA_OPTIONS_ERROR`, or `LZMA_MEM_ERROR`.
- Build signal: the fixed 4-byte property contract matches `simple_encoder.c`.
