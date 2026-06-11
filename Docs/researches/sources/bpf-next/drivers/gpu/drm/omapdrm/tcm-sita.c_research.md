# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/tcm-sita.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/tcm-sita.c`
- Purpose: implements SiTA, a bitmap-based TILER container manager for 1D/2D reservations.
- Important symbols: `r2l_b2t_1d()` searches right-to-left/bottom-to-top for contiguous 1D spans; `l2r_t2b()` searches left-to-right/top-to-bottom for 2D rectangles with alignment/offset constraints; `sita_reserve_1d/2d`, `sita_free`, `sita_init`.
- Dependencies: `tcm.h` interface, Linux bitmap APIs, spinlocks, slab allocation.
- Integration role: concrete allocator behind TILER area reservation, likely used by higher OMAP DMM/TILER code to place tiled mappings.
- Risks: file-global `mask[8]` is reused inside `l2r_t2b()` under the TCM spinlock, so concurrency is serialized per allocator call but the static scratch buffer is still a design smell; comments admit missing cases such as overlapping 4K boundaries and potential stride assumptions.
- Study notes: `slot_stride` and `slot_bytes` drive placement math; the algorithm optimizes for display-friendly geometry rather than general-purpose allocation quality.
