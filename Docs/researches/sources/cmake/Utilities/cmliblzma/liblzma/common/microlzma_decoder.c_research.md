# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/microlzma_decoder.c

## Purpose
Implements decoding of the MicroLZMA format, which wraps an LZMA1 stream with a negated properties byte and externally supplied compressed/uncompressed size metadata.

## Important APIs/Data Structures
- `lzma_microlzma_coder`: nested LZMA decoder, remaining compressed size, remaining or exact uncompressed size, dictionary size, and a flag for whether the first-byte properties have been consumed.
- `lzma_microlzma_decoder()`: public stream wrapper.
- `microlzma_decode()` and `microlzma_decoder_init()`: core logic and initializer.

## Control Flow
On the first call with input, the decoder reads one properties byte, bitwise-negates it, builds `lzma_options_lzma`, initializes an `LZMA1EXT` decoder, and feeds it a synthetic leading `0x00` byte because that is what the underlying LZMA decoder expects. Subsequent calls are plain nested LZMA decoding, but the wrapper clamps available input to `comp_size` and, when the uncompressed size is inexact, clamps output to the remaining allowed amount. Completion rules differ by mode: exact-size mode requires the nested decoder to end exactly when compressed bytes run out, while inexact-size mode forbids EOPM and instead returns `LZMA_STREAM_END` when the externally supplied uncompressed quota reaches zero.

## Dependencies
Depends on `lzma_decoder.h`, `lz_decoder.h`, LZMA property decode helpers, and generic filter initialization.

## Integration Points
This file adapts the standard LZMA decoder to the MicroLZMA framing contract instead of implementing a separate entropy engine.

## Risks
The format contract is narrow: compressed size must be exact, and “inexact uncompressed size” mode changes termination semantics substantially. The dummy-byte bootstrap is also a delicate integration detail; if the underlying LZMA decoder’s expectations change, MicroLZMA decoding breaks immediately.

## Test/Build Signals
Assertions check remaining-size bookkeeping, and the code explicitly rejects uncompressed sizes above `LZMA_VLI_MAX` because the nested LZ decoder APIs use `lzma_vli`.
