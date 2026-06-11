# Research: sources/bpf-next/drivers/block/zram/zram_drv.h

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/block/zram/zram_drv.h`
- Purpose: shared zram driver definitions for geometry constants, flag packing, per-slot metadata, statistics, compressor slot counts, and the top-level `struct zram`.
- Important symbols/configuration: `ZRAM_FLAG_SHIFT` packs object size into lower bits of `attr.flags` and reserves upper bits for `enum zram_pageflags`; `ZRAM_COMP_PRIORITY_MASK` plus `ZRAM_COMP_PRIORITY_BIT1/2` encode compressor priority in the same flag word; `ZRAM_MAX_COMPS` expands from 1 to 4 under `CONFIG_ZRAM_MULTI_COMP`; `struct zram_table_entry` stores either `handle`/flags or uses the same word as a bitlock; `struct zram` conditionally grows with writeback and debugfs fields.
- Dependencies: Linux rwsem and zsmalloc types, plus `zcomp.h` for compressor backend objects and parameter structs.
- Integration role: defines the ABI between `zram_drv.c` and the unseen compressor backend code; its compact layout is central to memory efficiency because there is one table entry per virtual zram page.
- Risks: the union between `__lock` and `attr.flags` makes locking/layout assumptions very tight; any expansion of page flags or compressor priority encoding must preserve `BUILD_BUG_ON(__NR_ZRAM_PAGEFLAGS ...)`; conditional fields mean code must remain aligned with Kconfig feature combinations.
- Study notes: understand `attr.flags` bit layout first; most helper logic in `zram_drv.c` is just read/write accessors over this packed format.
