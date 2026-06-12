# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_decoder.c

## Purpose
Implements the single-threaded streaming decoder for `.xz` Streams, including Block decoding, Index validation via hashing, footer verification, and optional concatenated-stream support.

## Important APIs/Data Structures
- `lzma_stream_coder`: sequence state, nested Block decoder, transient `lzma_block`, Stream Flags, `lzma_index_hash`, memory-limit fields, check-reporting flags, concatenation flags, and a shared scratch buffer.
- Public/internal APIs: `lzma_stream_decoder_init()`, `lzma_stream_decoder()`, `stream_decoder_memconfig()`, `stream_decoder_get_check()`.

## Control Flow
The state machine reads a Stream Header, reports requested check-related statuses, parses each Block Header, decodes Block filter properties into a local filter array, checks raw-decoder memory usage against `memlimit`, initializes and runs a Block decoder, appends observed block sizes to `index_hash`, then switches to Index decoding once `INDEX_INDICATOR` is seen. After the hashed Index validates, it reads the Stream Footer, verifies `backward_size` and Stream Flag equality, and either returns `LZMA_STREAM_END` or skips four-byte-aligned Stream Padding before resetting for the next concatenated Stream.

## Dependencies
Depends on `stream_decoder.h`, `block_decoder.h`, `index.h`, Block Header/Footer helpers, raw decoder memory-usage calculation, and the hash-based Index validator.

## Integration Points
This is the core forward `.xz` decoder used by the one-shot wrapper and mirrored conceptually by the multithreaded decoder in `stream_decoder_mt.c`.

## Risks
The decoder intentionally verifies the Index via hashes rather than constructing a full index, so debugging mismatches can be less transparent than with a materialized structure. Memory accounting is only an estimate stored in `memusage`, but it is the value exposed through `memconfig`, so consumers may rely on it operationally.

## Test/Build Signals
The implementation normalizes later-stream header magic failures to `LZMA_DATA_ERROR`, supports dynamic memlimit changes through `memconfig`, and has explicit policy branches for `LZMA_TELL_*` and `LZMA_IGNORE_CHECK`.
