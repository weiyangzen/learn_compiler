# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_decoder.c

## Purpose
Implements the Delta filter decoder, which reconstructs original bytes by adding previously seen bytes at a configured distance.

## Important APIs/Data Structures
- `lzma_delta_decoder_init()`: installs Delta decode callbacks into a filter slot.
- `lzma_delta_props_decode()`: decodes the 1-byte Delta property block into `lzma_options_delta`.
- `decode_buffer()`: applies the delta transformation in place using the rolling history buffer.

## Control Flow
`delta_decode()` first asks the next filter in the chain to produce bytes into the caller’s output buffer, then post-processes only the newly written region with `decode_buffer()`. The byte-wise decode updates the circular history with the reconstructed bytes, not the encoded bytes.

## Dependencies
Depends on `delta_decoder.h`, `delta_private.h`, and the shared initializer in `delta_common.c`.

## Integration Points
Acts as a raw filter in liblzma’s filter chain. It can sit after another decoder in the chain and mutates that decoder’s output in place.

## Risks
The transformation assumes an 8-bit wraparound history index and exactly one property byte. Null output pointers are tolerated only because size zero short-circuits the in-place decode step. Compiler-specific codegen problems are documented via the NVHPC `novector` pragma.

## Test/Build Signals
Useful tests cover round-trip decode against the encoder, property decoding, and chained-filter behavior. Build differences under `__NVCOMPILER` are a notable signal.
