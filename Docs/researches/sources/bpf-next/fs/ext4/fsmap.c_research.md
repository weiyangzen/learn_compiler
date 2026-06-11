# Research: sources/bpf-next/fs/ext4/fsmap.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/fsmap.c`
- Purpose: implements ext4’s `getfsmap` support, translating free space and fixed metadata ownership into fsmap records for userspace queries.
- Important symbols/configuration: `ext4_getfsmap`, `ext4_getfsmap_helper`, `ext4_getfsmap_datadev`, `ext4_getfsmap_logdev`, `ext4_getfsmap_find_fixed_metadata`; it uses synthetic owners like `EXT4_FMR_OWN_FREE`, `EXT4_FMR_OWN_LOG`, `EXT4_FMR_OWN_INODES`.
- Dependencies: `fsmap.h` internal types, `linux/fsmap.h` userspace ABI, mballoc range queries (`ext4_mballoc_query_range`), group descriptor helpers, external journal device handling, list sorting, and tracepoints.
- Integration role: assembles a unified block-ownership view by merging three sources: fixed metadata extents, free extents from buddy bitmaps, and the external log device if present. It also synthesizes “unknown owner” gaps when there are unmapped ranges between known records.
- Risks: correctness depends on key ordering, device ordering, and careful gap accounting via `gfi_next_fsblk`. The code allocates and mutates linked lists of metadata extents during queries, so early exits must free state cleanly. Count-only mode and real formatting mode share logic, which raises off-by-one risk.
- Study notes: `ext4_getfsmap_helper` is the central formatter/gap detector. The metadata path is not a reverse-map btree; it is reconstructed from known fixed locations plus free-space scans.
