# Research: sources/bpf-next/mm/kmsan/init.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/init.c`
Purpose: early boot and runtime initialization for KMSAN metadata, especially before the normal page allocator is available.

Important symbols/configuration:
- Deferred metadata range tracking: `start_end_pairs[NUM_FUTURE_RANGES]`, `future_index`, `kmsan_record_future_shadow_range()`.
- Early shadow/origin setup: `kmsan_init_shadow()`.
- Memblock-to-pagealloc transition support: `held_back[NR_PAGE_ORDERS]`, `kmsan_memblock_free_pages()`.
- Leftover block recycling: `smallstack`, `do_collection()`, `collect_split()`, `kmsan_memblock_discard()`.
- Final runtime activation: `kmsan_init_runtime()` sets up `current`, discards leftovers, logs warnings, then sets `kmsan_enabled = true`.

Dependencies:
- Memblock, node iteration, section symbols (`_sdata`, `_edata`), page allocator internals, `kmsan_setup_meta()`, `kmsan_init_alloc_meta_for_range()`.

Integration role:
- Ensures existing kernel mappings and future early-allocated memory receive shadow/origin storage before normal runtime operation.
- During memblock teardown, converts available physical pages into a 3-way split: one data block plus one shadow and one origin block.

Risks:
- `NUM_FUTURE_RANGES` is fixed; overflow only warns.
- Range merge logic is intentionally simple and assumes a small number of ranges.
- The memblock discard/collection path is intricate: it recursively splits leftover higher-order blocks to salvage metadata pairings and return only 1/3 of memory as usable data.
- Boot-time assumptions are strong; misuse outside init path would be unsafe.

Study notes:
- This file explains where metadata pages come from for early kernel memory before regular allocation hooks exist.
- `kmsan_enabled` flips only at the end of `kmsan_init_runtime()`, after current task context and leftover metadata handling are ready.
