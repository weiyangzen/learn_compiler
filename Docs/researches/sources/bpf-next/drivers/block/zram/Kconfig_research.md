# Research: sources/bpf-next/drivers/block/zram/Kconfig

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/Kconfig`
Purpose: Kconfig surface for zram and optional compression/writeback/tracking features. Important configuration: `CONFIG_ZRAM` selects `ZSMALLOC`; backend booleans gate compressor objects; `ZRAM_DEF_COMP_*` choice feeds the synthesized string symbol `ZRAM_DEF_COMP`; optional features include `ZRAM_WRITEBACK`, `ZRAM_TRACK_ENTRY_ACTIME`, `ZRAM_MEMORY_TRACKING`, and `ZRAM_MULTI_COMP`. Dependencies/integration: ties compressor backends to kernel library configs (`LZO`, `LZ4`, `ZSTD`, `ZLIB`, `842`) and expresses when debugfs or writeback-related tracking is required.

Risks/study notes: `ZRAM_BACKEND_FORCE_LZO` ensures at least one backend exists when no alternatives are selected, which matters because `zcomp.c` expects a nonempty backend array. The default-compressor choice is compile-time policy, not runtime discovery. `ZRAM_MEMORY_TRACKING` implicitly selects access-time tracking, so feature cost is layered.
