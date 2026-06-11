# Research: sources/bpf-next/kernel/power/snapshot.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/snapshot.c`
- Purpose: core in-memory snapshot engine for hibernation. It builds memory bitmaps, decides which pages are saveable, allocates copy storage, serializes/deserializes image contents, and manages restore-time page safety.
- Important symbols: `reserved_size`, `image_size`, `create_basic_memory_bitmaps()`, `hibernate_preallocate_memory()`, `swsusp_save()`, `snapshot_read_next()`, `snapshot_write_next()`, `snapshot_write_finalize()`, `restore_highmem()`, `register_nosave_region()`.
- Dependencies: MM/page allocator internals, zone iteration, highmem handling, direct-map/pagealloc helpers, strict-RWX page protection, architecture header hooks, and the bitmap/page-state contract shared with `swap.c` and `hibernate.c`.
- Integration role: this is the hibernation image format producer/consumer in RAM. `swap.c` streams pages through `snapshot_*`; `hibernate.c` manages transition sequencing around it.
- Risks and study notes: safety depends on the forbidden/free bitmap discipline and “safe page” allocation strategy during restore; control flow distinguishes zero pages, metadata pages, copied pages, and highmem conflict PBEs; restore-time write-protect support is optional and architecture/config dependent; bitmap and allocator logic is dense and central to correctness.
