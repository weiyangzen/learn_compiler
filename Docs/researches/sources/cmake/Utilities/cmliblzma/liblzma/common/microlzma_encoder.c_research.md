# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/microlzma_encoder.c

## Purpose
Encodes data into the MicroLZMA format by wrapping the normal LZMA1 encoder and replacing the first output byte with the negated properties byte.

## Important APIs/Data Structures
- `lzma_microlzma_coder`: nested LZMA encoder plus cached properties byte.
- `lzma_microlzma_encoder()`: public wrapper.
- `microlzma_encode()` and `microlzma_encoder_init()`: main encode path and setup.

## Control Flow
Initialization encodes the user’s LZMA options into a properties byte and installs a nested `LZMA1` encoder. During encoding, the wrapper asks the nested encoder to set an output limit based on the currently available buffer space, runs the encoder, requires it to terminate with `LZMA_STREAM_END`, overwrites the first output byte with `~props`, and then rewrites `*in_pos` based on how many uncompressed bytes the nested encoder actually accepted under that output cap.

## Dependencies
Depends on `lzma_encoder.h`, LZMA lc/lp/pb property helpers, and generic filter initialization.

## Integration Points
Like the decoder, this file is a framing adapter around the normal LZMA1 codec rather than an independent compression engine.

## Risks
The wrapper depends on the nested encoder’s `set_out_limit()` support and on the assumption that successful MicroLZMA emission always ends in one nested-stream termination event. It also intentionally treats a nested `LZMA_OK` result as programmer error, so unexpected lower-level streaming behavior would surface as hard failure.

## Test/Build Signals
Assertions capture key contracts such as minimum space for the properties byte and consistency between the output-limited encode and the reported `uncomp_size`.
