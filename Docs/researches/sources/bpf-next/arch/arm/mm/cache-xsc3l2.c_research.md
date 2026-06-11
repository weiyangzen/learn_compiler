# Research: sources/bpf-next/arch/arm/mm/cache-xsc3l2.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-xsc3l2.c`
XScale3 L2 cache support that detects presence via CP15, exposes `outer_cache` range methods, and handles highmem by temporarily mapping physical addresses to virtual addresses for MVA-based L2 operations. Important symbols are `xsc3_l2_present`, `xsc3_l2_inv_all`, `xsc3_l2_flush_all`, `l2_map_va`/`l2_unmap_va`, and `CR_L2`. It integrates via `core_initcall(xsc3_l2_init)` and only installs `outer_cache` hooks if the CPU is XSC3 with L2 already enabled. Risks/study notes: maintenance operations are MVA-based rather than PA-based, so the temporary mapping logic is essential; this file is a good example of highmem interaction in cache-controller code.
