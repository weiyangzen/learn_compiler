# Research: sources/bpf-next/lib/zstd/compress/clevels.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/compress/clevels.h`
- Purpose: static preset table mapping zstd compression levels and rough source-size classes to `ZSTD_compressionParameters`.
- Important symbols/configuration: `ZSTD_MAX_CLEVEL` is `22`; `ZSTD_defaultCParameters[4][23]` covers four source-size buckets: `>256 KB`, `<=256 KB`, `<=128 KB`, `<=16 KB`. Each entry stores window/hash/chain/search/minMatch/targetLength/strategy-style fields in `ZSTD_compressionParameters`.
- Dependencies: `<linux/zstd.h>` for the parameter struct and strategy enum values.
- Integration role: policy/configuration data used by higher-level compression setup code to translate user-facing compression levels into concrete algorithm choices.
- Risks: pure data, but highly format/performance-sensitive. Any edits change compression ratio, speed, and memory behavior across all callers; comments are the only local schema for each tuple position.
- Study notes: the table shows the progression from `ZSTD_fast` through lazy/btopt/btultra strategies and how small-input presets reduce window/log settings.
