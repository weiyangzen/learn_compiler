# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_internal.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_internal.h`
- Purpose: central internal compressor header for `lib/zstd/compress`; defines compressor state, sequence storage, entropy-table containers, window management, hashing, repcode handling, workspace sizing, and private/shared function prototypes.
- Important symbols/configuration: `ZSTD_CCtx_s`, `ZSTD_CCtx_params_s`, `ZSTD_MatchState_t`, `SeqStore_t`, `ZSTD_window_t`, `optState_t`, `ldmState_t`, `ZSTD_blockState_t`, `ZSTD_dictMode_e`, `ZSTD_CParamMode_e`, `ZSTD_selectBlockCompressor()`, `TMP_WORKSPACE_SIZE`, `ZSTD_MAX_NB_BLOCK_SPLITS`, `ZSTD_WINDOW_START_INDEX`, `ZSTD_CURRENT_MAX`.
- Dependencies: pulls core ABI/types from `../common/zstd_internal.h`, workspace management from `zstd_cwksp.h`, bit helpers from `../common/bits.h`, and pre-split workspace sizing from `zstd_preSplit.h`. Many inline helpers depend on low-level memory macros and FSE/HUF constants defined elsewhere.
- Integration role: this is the contract layer shared by fast matchfinders, literal/sequence encoders, superblock splitting, dictionary handling, streaming state, and external sequence producer support. The inline helpers here shape both performance and correctness of all block compressors.
- Risks: many routines rely on strict invariants rather than defensive checks: only one “long” literal/match length per `SeqStore_t`, external sequences are explicitly unvalidated, window overflow correction assumes power-of-two `maxDist`, and heavy pointer arithmetic plus inline x86 asm in `ZSTD_selectAddr()` make this performance-critical and architecture-sensitive.
- Study notes: trace data flow as `ZSTD_window_update()` -> matchfinder fills/stores `SeqDef` via `ZSTD_storeSeq()` -> codes derived with `ZSTD_LLcode()`/`ZSTD_MLcode()` -> entropy encoded. Also track repcode transitions through `ZSTD_updateRep()` and long-sequence reconstruction through `ZSTD_getSequenceLength()`.
