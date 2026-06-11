# Research: sources/bpf-next/lib/lz4/lz4hc_compress.c

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lz4/lz4hc_compress.c`
Purpose: high-compression LZ4 encoder for the kernel, with optimal parsing heuristics and streaming dictionary support.

Important symbols/configuration:
- `LZ4HC_CCtx_internal` state is initialized by `LZ4HC_init()` with `hashTable`, `chainTable`, base pointers, and limits.
- Match-finder core: `LZ4HC_Insert`, `LZ4HC_InsertAndFindBestMatch`, `LZ4HC_InsertAndGetWiderMatch`.
- Sequence emitter: `LZ4HC_encodeSequence()`.
- Main parser: `LZ4HC_compress_generic()` uses a multi-match search (`ml`, `ml2`, `ml3`) to prefer better future matches over greedy current ones.
- Exported streaming APIs: `LZ4_resetStreamHC`, `LZ4_loadDictHC`, `LZ4_compress_HC_continue`, `LZ4_saveDictHC`.

Dependencies:
- Shares `lz4defs.h` helpers/constants with normal LZ4.
- Requires `linux/lz4.h` types via `lz4defs.h`; uses kernel `memset`/module support.

Integration role:
- Provides a slower, higher-ratio alternative to `lz4_compress.c`, with the same general LZ4 block format and similar dictionary/streaming behavior.

Risks:
- Complex control flow around `_Search2`/`_Search3` is optimization-sensitive and easy to regress.
- Chain-table distance limiting and external-dictionary rebasing are correctness-critical for long streams.
- `LZ4_compress_HC_extStateHC()` requires aligned state memory; misaligned work memory returns `0`.

Study notes:
- Focus on the parsing strategy, not just the encoding format: this file’s main difference from normal LZ4 is better match selection, not a different block syntax.
- `OPTIMAL_ML` and `maxNbAttempts = 1 << (compressionLevel - 1)` are the main tuning levers.
