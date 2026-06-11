# Research: sources/bpf-next/lib/zstd/compress/zstd_fast.c

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_fast.c`
- Purpose: implements the single-hash “fast” matchfinders for no-dictionary, attached-dictionary, and external-dictionary modes, plus hash-table preload helpers.
- Important symbols/configuration: `ZSTD_fillHashTable*()`, `ZSTD_match4Found_cmov()`, `ZSTD_match4Found_branch()`, `ZSTD_compressBlock_fast_*_generic()`, wrapper generation via `ZSTD_GEN_FAST_FN`, and public dispatchers `ZSTD_compressBlock_fast*()`. `useCmov` selection depends on `windowLog`.
- Dependencies: uses compressor-internal hashing/counting/sequence helpers and window/dictionary utilities. Relies on common memory-read macros and prefetch helpers.
- Integration role: this is the simplest high-speed block compressor family. It feeds `SeqStore_t` and repcode state, and its preload helpers initialize CDict/CCtx hash tables in slightly different ways.
- Risks: performance depends on precise instruction ordering; comments explicitly warn that innocuous source rewrites can reintroduce branches. Repcode invalidation/restoration for out-of-window offsets is subtle, especially in ext-dict mode. Many safety checks rely on intentional unsigned underflow patterns.
- Study notes: the pipeline comment is the key to reading this file. Start with `ZSTD_compressBlock_fast_noDict_generic()` to understand the staged search loop, then compare dictionary variants for how they swap candidate bases and boundary checks.
