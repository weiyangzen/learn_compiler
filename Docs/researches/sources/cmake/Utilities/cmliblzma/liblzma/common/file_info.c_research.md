# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/file_info.c

## Purpose
Implements reverse-oriented `.xz` file inspection that reconstructs file metadata into a combined `lzma_index` without decoding payload data. It is built to walk from the end of a file toward the beginning, validating each Stream Footer, Index, and Stream Header pair.

## Important APIs/Data Structures
- `lzma_file_info_coder`: state object tracking reverse-scan sequence, current/target file positions, temporary buffer, per-stream padding, nested Index decoder, and the final combined index.
- `lzma_file_info_decoder()`: public entry point that installs this coder on an `lzma_stream`.
- `fill_temp()`, `seek_to_pos()`, `reverse_seek()`, `decode_index()`: helpers for bounded reverse reads, in-buffer seeking, external seek requests, and delegated Index decoding.
- `file_info_decoder_memconfig()`: reports combined memory from already-built indexes and the in-flight Index decoder.

## Control Flow
The state machine starts by validating the first Stream Header magic, then repeatedly scans backward for Stream Padding, decodes the Stream Footer, initializes and runs `index_decoder`, seeks backward to the matching Stream Header, compares header/footer flags, stores padding and stream flags into the decoded index, and concatenates that per-stream index into `combined_index`. When the scan reaches offset zero, the combined index is returned and the input buffer is marked consumed because internal seeks may have bypassed exact byte accounting.

## Dependencies
Depends directly on `index_decoder.h` and, through that API surface, on `lzma_index_*` management, Stream Header/Footer decode helpers, and `lzma_stream_flags_compare()`. It also relies on generic buffer-copy and allocator helpers from liblzma common infrastructure.

## Integration Points
The file is the glue between stream-structure parsing and the standalone Index decoder. It communicates external repositioning through `LZMA_SEEK_NEEDED` and `lzma_stream.seek_pos`, so callers can drive reverse file I/O without exposing random-access logic to the rest of liblzma.

## Risks
Correctness depends on careful synchronization between `file_cur_pos`, `file_target_pos`, and `*in_pos`; a mismatch would corrupt all later seeks. Memory-limit handling is subtle because already-decoded indexes and the currently-decoding index are accounted separately. The code intentionally converts mid-file `LZMA_FORMAT_ERROR` cases into `LZMA_DATA_ERROR`, so consumers expecting raw footer/header decode errors need to understand that normalization.

## Test/Build Signals
The file contains many structural assertions around file bounds, cached buffer use, and index sizes. It exposes a `memconfig` hook, uses `LZMA_API` for the public wrapper, and is written to tolerate tiny caller buffers as well as whole-file buffers by preferring internal seeks when possible.
