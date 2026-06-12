# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_decoder.h

## Purpose
Declares the simple-filter property decoder used to parse BCJ `start_offset` properties from raw filter metadata.

## Important APIs/data structures
- `lzma_simple_props_decode(void **options, const lzma_allocator *allocator, const uint8_t *props, size_t props_size)`.

## Control flow
No implementation is present. The declaration defines the property-decoding half of the simple-filter property contract used during decoder setup.

## Dependencies
- Includes `simple_coder.h`.

## Integration points
- Paired with `simple_encoder.h` and implemented in `simple_decoder.c`.
- Used by filter registration code that needs a property parser for BCJ/simple filters.

## Risks
- Minimal header; the main risk is keeping decoder-side property semantics aligned with the encoder and with `lzma_simple_coder_init()` alignment checks.

## Test/build signals
- Build signal: dedicated header separates property parsing from architecture-specific init declarations.
