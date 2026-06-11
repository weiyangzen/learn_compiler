# Research: sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.c`
- Purpose: shared iSCSI PagePod Manager for Direct Data Placement resource allocation and DDP tag construction.
- Important symbols: `cxgbi_ppm_init()` builds the global/per-CPU allocation state; `cxgbi_ppm_ppods_reserve()` and `cxgbi_ppm_ppod_release()` allocate/free pagepod ranges; `cxgbi_ppm_make_ppod_hdr()` writes hardware pagepod headers; `ppm_get_cpu_entries()` and `ppm_get_entries()` implement per-CPU and global bitmap allocation.
- Dependencies: percpu memory, bitmaps, krefs, vmalloc, and the tag/pagepod format defined in `libcxgb_ppm.h`.
- Integration role: centralized allocator for DDP-capable consumers that need stable pagepod indices, colors, and tags mapped onto hardware memory.
- Risks: the allocator splits indices between per-CPU and shared pools, so off-by-one errors in `pool_rsvd`, `base_idx`, or bitmap sizing would corrupt global allocation state; the EDRAM-contiguity check is strict and the “reserve 1 ppod in bitmap” DDR boundary handling is non-obvious.
- Study notes: the key abstraction is “software index -> hardware pagepod index + color -> DDP tag”. Read `ppm_mark_entries()` and `cxgbi_ppm_make_ddp_tag()` together.
