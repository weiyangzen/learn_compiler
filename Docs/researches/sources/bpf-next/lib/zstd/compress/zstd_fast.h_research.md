# Research: sources/bpf-next/lib/zstd/compress/zstd_fast.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_fast.h`
- Purpose: internal declarations for the fast matchfinder family.
- Important symbols/configuration: `ZSTD_fillHashTable()`, `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, `ZSTD_compressBlock_fast_extDict()`.
- Dependencies: includes `../common/mem.h` and `zstd_compress_internal.h`.
- Integration role: the common entry surface used by compressor selection code and setup logic to preload hash tables or run a fast strategy block pass.
- Risks: no defensive wrappers; callers must supply correctly initialized `ZSTD_MatchState_t`, `SeqStore_t`, and repcode history.
- Study notes: like `zstd_double_fast.h`, this file is mostly wiring; the real study target is the `.c` implementation and the shared invariants from `zstd_compress_internal.h`.
