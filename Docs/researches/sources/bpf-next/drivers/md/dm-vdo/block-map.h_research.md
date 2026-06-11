# Research: sources/bpf-next/drivers/md/dm-vdo/block-map.h

Source group: `group-002084-7b022fff2d35`
Grouped report: `Docs/researches/groups/group-002084-7b022fff2d35_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/block-map.h`
- Purpose: declares block-map public API and the core in-memory metadata structures used by the block-map cache, tree pages, zones, and forest.
- Important symbols/configuration: `BLOCK_MAP_VIO_POOL_SIZE`, `enum vdo_page_buffer_state`, `enum vdo_page_write_status`, `struct page_info`, `struct vdo_page_completion`, `struct tree_page`, `struct dirty_lists`, `struct block_map_zone`, `struct block_map`, and helper `vdo_convert_maximum_age()`.
- Dependencies visible here: `admin-state`, `completion`, `encodings`, `int-map`, `statistics`, `vio`, `wait-queue`, plus numeric/types headers for fixed-size metadata fields.
- Integration role: defines the contracts used by `data-vio` and other VDO subsystems to fetch/update mapping pages, traverse the forest, manage growth/drain/resume, and aggregate cache statistics.
- Risks: several structures are concurrency-sensitive despite limited locking; comments establish a single-thread-per-zone model, so misuse from the wrong thread is a design error. Layout details like `__packed`, `__counted_by(zone_count)`, and fixed-size arrays are ABI/tooling-relevant and likely relied on by low-level code.
- Study notes: read the file comments carefully first; they explain the intended threading model better than the call sites do. The distinction between cache leaf pages (`page_info`) and tree pages (`tree_page`) is central to understanding `block-map.c`.
