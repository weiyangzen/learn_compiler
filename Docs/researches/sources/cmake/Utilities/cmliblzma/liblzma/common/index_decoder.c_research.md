# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index_decoder.c

## Purpose
Implements streaming and buffer-based decoding of an `.xz` Index field into an `lzma_index`, with memory-limit enforcement and CRC validation.

## Important APIs/Data Structures
- `lzma_index_coder`: state machine holding decode sequence, memlimit, target index, caller-visible result pointer, current record values, VLI decode position, and CRC.
- Public/internal APIs: `lzma_index_decoder_init()`, `lzma_index_decoder()`, `lzma_index_buffer_decode()`, and `index_decoder_memconfig()`.

## Control Flow
`index_decode()` walks through `SEQ_INDICATOR`, record-count VLI, memusage check, repeated unpadded/uncompressed VLI pairs, padding bytes, and trailing CRC32. Record pairs are appended directly to `coder->index` as they decode. Successful CRC completion publishes the built index via `*index_ptr` and clears local ownership to avoid freeing it in `end()`. The buffer API wraps the same state machine, restoring input position on failure and upgrading some partial-input outcomes to `LZMA_DATA_ERROR`.

## Dependencies
Depends on `index_decoder.h`, `check.h`, `lzma_index_*` APIs from `index.c`, CRC32 helpers, and generic VLI decoding infrastructure.

## Integration Points
Used directly by public Index decoding APIs and indirectly by `file_info.c` when reconstructing indexes from existing `.xz` files.

## Risks
Memory-limit logic is tied to the record count VLI; until that count is known, reported memusage can be only a lower bound. The decoder intentionally treats a wrong Index Indicator as `LZMA_DATA_ERROR`, because common usage is backward parsing from a known Stream Footer rather than format probing.

## Test/Build Signals
The file exposes a `memconfig` hook for dynamic limit adjustments and contains explicit behavior for fuzzing builds around CRC mismatch reporting. The stack-allocated buffer wrapper is also a signal that the state machine is expected to be restartable and self-contained.
