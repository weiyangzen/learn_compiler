# Research: sources/bpf-next/mm/cma_debug.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/cma_debug.c`
- Purpose: debugfs interface for inspecting and manually exercising CMA areas.
- Important symbols: read handlers for `count`, `used`, `maxchunk`; write handlers `alloc` and `free`; internal list `struct cma_mem` tracks allocations made through debugfs so they can be freed later.
- Dependencies: `debugfs`, CMA core APIs `cma_alloc()`/`cma_release()`, `cma_bitmap_maxno()`, and `CONFIG_CMA_DEBUGFS` fields (`mem_head`, `mem_head_lock`, `dfs_bitmap`) from `struct cma`.
- Integration role: exposes per-area directories under `/sys/kernel/debug/cma`, including per-range `base_pfn` and bitmap dumps, plus backward-compatible symlinks to range 0.
- Risks: partial free only works when `order_per_bit == 0`; otherwise it logs and leaves allocation tracked. This is a debugging tool, so writes can actively consume/release CMA memory and affect normal allocator behavior.
- Study notes: `cma_maxchunk_get()` computes largest contiguous free extent by scanning clear bitmap ranges; bitmap export is cast to `u32 *`, so it is a raw internal view rather than a stable user ABI.
