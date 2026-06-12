# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/alone_decoder.c

## Purpose
Implements streaming decode support for legacy `.lzma` / LZMA_Alone files.

## Important APIs/Data Structures
- `lzma_alone_coder` stores parser state, decoded `lzma_options_lzma`, memlimit data, and the downstream `lzma_next_coder`.
- `lzma_alone_decoder_init(...)` initializes the decoder.
- `lzma_alone_decoder(...)` is the public stream setup API.
- `alone_decoder_memconfig(...)` exposes memory usage and limit changes.

## Control Flow
`alone_decode` walks a small state machine: read properties, accumulate four dictionary-size bytes, accumulate eight uncompressed-size bytes, compute decoder memory usage, instantiate an `LZMA_FILTER_LZMA1EXT` chain, then delegate all payload decoding to the nested coder. The `picky` mode applies extra header plausibility checks to reduce false positives.

## Dependencies
Depends on `alone_decoder.h`, `lzma_decoder.h`, and `lz_decoder.h`, plus raw filter initialization helpers from the common core.

## Integration Points
Used directly by `lzma_alone_decoder` and indirectly by `auto_decoder.c` when format autodetection falls back to `.lzma`.

## Risks
Header parsing is intentionally permissive unless `picky` is set, so false positives are possible. Memory-usage estimation occurs before nested decoder initialization and must stay consistent with the actual LZMA1EXT decoder.

## Test/Build Signals
The code exposes `LZMA_RUN` and `LZMA_FINISH` only. Build-time behavior is mostly stable, but runtime semantics depend on `memlimit` and on whether callers use the stricter autodetect path with `picky = true`.
