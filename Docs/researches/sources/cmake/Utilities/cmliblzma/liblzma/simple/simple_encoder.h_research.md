# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_encoder.h

## Purpose
Declares the property-encoding helpers for simple/BCJ filters.

## Important APIs/data structures
- `lzma_simple_props_size(uint32_t *size, const void *options)`
- `lzma_simple_props_encode(const void *options, uint8_t *out)`

## Control flow
No implementation logic here; the header exposes the serialization half of the BCJ/simple `start_offset` property contract.

## Dependencies
- Includes `simple_coder.h`.

## Integration points
- Consumed by raw encoder filter registration code and implemented in `simple_encoder.c`.

## Risks
- Must remain aligned with `simple_decoder.h`/`.c` and with the runtime alignment checks inside `simple_coder.c`.

## Test/build signals
- Build signal: separates property encoding from architecture init declarations for the simple-filter subsystem.
