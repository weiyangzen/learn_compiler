# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_cp.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_cp.c`
- Purpose: translates a guest-provided s390 channel program into a host-runnable form for `vfio-ccw`, including copying CCWs, following TIC chains, pinning guest pages, and fabricating/rewriting IDALs.
- Important symbols: `struct page_array` tracks IOVAs and pinned pages; `struct ccwchain` represents one copied CCW segment; `cp_init`, `cp_prefetch`, `cp_get_orb`, `cp_update_scsw`, `cp_free`, `cp_iova_pinned` form the public lifecycle/API. Helpers like `ccw_count_idaws`, `get_guest_idal`, `page_array_pin`, `ccwchain_handle_ccw` do the heavy lifting.
- Dependencies: uses VFIO DMA helpers (`vfio_dma_rw`, `vfio_pin_pages`, `vfio_unpin_pages`), s390 CCW/ORB/SCSW types, IDAL helpers from `<asm/idals.h>`, and private device embedding via `vfio_ccw_private`.
- Integration role: `vfio_ccw_fsm.c` calls `cp_init`/`cp_prefetch` before `ssch`; completion paths call `cp_update_scsw` and `cp_free`; `vfio_ccw_ops.c` uses `cp_iova_pinned` to react to DMA invalidations.
- Risks: many paths assume strict lifecycle correctness (`initialized` guards but callers must obey); page pin/unpin correctness is critical for IOMMU invalidation safety; comments note support limitations around IDAW size/format; `cp_prefetch` error handling partially shortens `ch_len` for later cleanup, so bugs here would leak or double-free translated CCWs/IDALs.
- Study notes: read this as a translation pipeline: guest CCWs -> chain discovery -> per-CCW address translation -> ORB rewrite -> completion CPA fixup back to guest addresses.
