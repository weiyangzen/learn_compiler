# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_buffer_decoder.c

## Purpose
Provides single-call raw filter-chain decoding for callers that already know the exact filter chain and want a buffer-to-buffer API instead of streaming `lzma_code()` usage.

## Important APIs/Data Structures
- `lzma_raw_buffer_decode()`: validates arguments, initializes a temporary raw decoder, runs it with `LZMA_FINISH`, and normalizes return codes for one-shot use.
- `lzma_next_coder next = LZMA_NEXT_CODER_INIT`: temporary internal coder holder used only for the duration of the call.

## Control Flow
The function validates bounds, builds a raw decoder with `lzma_raw_decoder_init()`, snapshots input and output positions, and invokes `next.code()`. If the chain ends cleanly, `LZMA_STREAM_END` is translated to `LZMA_OK`. If decoding stalls with `LZMA_OK`, the function infers whether the problem is truncation or a too-small output buffer, including a one-byte retry probe for the ambiguous “all input consumed and output full” case. On failure it restores both positions before freeing the temporary coder.

## Dependencies
Depends only on `filter_decoder.h` in this file, which pulls in the raw decoder initialization contract and the generic coder lifecycle helpers.

## Integration Points
This is the convenience façade for the streaming raw decoder stack assembled in `filter_decoder.c` and `filter_common.c`. It is useful for block-local transforms and property-decoded filter pipelines where the caller already owns the full input and output buffers.

## Risks
The ambiguity resolution probe re-enters the decoder after an initial inconclusive run; any future decoder implementation that stops being safely re-callable in that state would break this logic. The API intentionally restores `*in_pos` and `*out_pos` on error, so callers cannot inspect partial progress after a failed one-shot decode.

## Test/Build Signals
The function is assertion-heavy around the “stalled with `LZMA_OK`” paths and is small enough that build issues would likely show up as link failures against `lzma_raw_decoder_init()` or coder lifecycle helpers.
