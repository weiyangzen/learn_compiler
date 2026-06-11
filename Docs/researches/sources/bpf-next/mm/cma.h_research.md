# Research: sources/bpf-next/mm/cma.h

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/cma.h`
- Purpose: private CMA mm-layer header defining internal CMA data structures and helper prototypes shared by CMA core/debugfs/sysfs code.
- Important symbols: `struct cma_memrange` with `base_pfn`, `count`, and union of pre-activation `early_pfn` vs post-activation `bitmap`; `struct cma` with counts, locks, ranges, flags, NUMA node, and optional debugfs/sysfs state; `enum cma_flags`; `cma_bitmap_maxno()`.
- Dependencies: kernel object/debugfs types behind `CONFIG_CMA_SYSFS` and `CONFIG_CMA_DEBUGFS`; public CMA API types from `<linux/cma.h>` are assumed.
- Integration role: establishes the ABI between `cma.c`, `cma_debug.c`, and `cma_sysfs.c`, especially the multi-range representation and optional instrumentation fields.
- Risks: the `early_pfn`/`bitmap` union makes lifecycle ordering important; users must not treat a range as activated until bitmaps exist. Conditional fields mean code must respect config guards.
