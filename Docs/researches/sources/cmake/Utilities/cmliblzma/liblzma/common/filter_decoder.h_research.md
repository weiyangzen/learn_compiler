# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_decoder.h

## Purpose
Provides the internal declaration for raw filter-chain decoder initialization.

## Important APIs/Data Structures
- `lzma_raw_decoder_init(lzma_next_coder *next, const lzma_allocator *allocator, const lzma_filter *options)`: installs a raw decoder chain into an internal `lzma_next_coder`.

## Control Flow
The header itself has no logic; it exists so wrapper files like `filter_buffer_decoder.c` and other internal users can initialize a raw decoder without going through the public `lzma_stream` façade.

## Dependencies
Includes `common.h`, so it inherits the shared coder, allocator, and filter type definitions from liblzma internals.

## Integration Points
It is the narrow handshake point between the low-level decoder registry in `filter_decoder.c` and higher-level convenience wrappers that need raw decoding.

## Risks
Because this is an internal header with a single declaration, the main risk is declaration drift: if the init signature changes in the implementation and this header is not updated, downstream internal wrappers will miscompile or fail to link.

## Test/Build Signals
Its small surface area means build failures are the primary signal. There are no file-local tests or runtime checks here.
