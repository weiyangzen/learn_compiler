# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/alone_encoder.c

## Purpose
Implements streaming encoding of legacy LZMA_Alone files by prefixing raw LZMA1 payloads with the classic 13-byte `.lzma` header.

## Important APIs/Data Structures
- `lzma_alone_coder` stores a nested coder, sequence state, and the serialized header buffer.
- `alone_encoder_init(...)` constructs the header and initializes a `LZMA_FILTER_LZMA1` encoder.
- `lzma_alone_encoder(...)` is the public stream setup API.

## Control Flow
Encoding runs as a two-state machine: copy the prepared 13-byte header to the output, then delegate all subsequent work to the nested LZMA1 encoder. Initialization validates properties, rounds dictionary size into a decoder-friendly form, writes an unknown uncompressed size (`0xFF...FF`), and builds the filter chain.

## Dependencies
Depends on `common.h` and `lzma_encoder.h`, plus common buffer-copy and filter-init helpers.

## Integration Points
Used by callers that need `.lzma` output instead of `.xz`. It wraps the normal LZMA1 encoder while preserving old container semantics.

## Risks
Header compatibility matters: dictionary rounding is a deliberate interoperability choice, and the encoder always writes “unknown size plus EOPM” semantics rather than a fixed output size.

## Test/Build Signals
The fixed `ALONE_HEADER_SIZE` and explicit action support (`RUN` and `FINISH`) show that this is a container wrapper around an existing streaming encoder, not a standalone compression engine.
