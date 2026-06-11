# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_dmm_priv.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_dmm_priv.h`
Private DMM/TILER hardware definitions and internal structs. It provides register offsets/bit masks, PAT status/error semantics, descriptor/control formats, refill-buffer sizing constants, OMAP5 LUT offset rules, and internal engine/transaction/device structs used by the tiler implementation. Depends on TCM/allocator concepts not shown here and low-level DMA/page types. Study note: this is the internal contract for `omap_dmm_tiler.c`; most fields map directly to the DMM refill-engine model.
