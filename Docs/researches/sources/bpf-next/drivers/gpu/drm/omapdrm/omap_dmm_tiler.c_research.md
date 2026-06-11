# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_dmm_tiler.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_dmm_tiler.c`
Full OMAP DMM/TILER driver: DMM register access, DRA7 erratum i878 DMA-based workaround, refill-engine management, PAT transaction building/commit, tiler reservation/pin/unpin APIs, address/stride utilities, debugfs map rendering, PM resume refill, and platform probe/remove. Important symbols are `fill()`, `tiler_pin()/unpin()`, `tiler_reserve_*()`, `tiler_tsptr()/ssptr()`, global `omap_dmm`, and the IRQ-driven refill-engine release path. Depends on DMAengine, page/DMA mapping, TCM allocators, platform resources/IRQs, and its private header; integration role is to back tiled GEM buffers and ywrap scrolling with DMM hardware. Risks are substantial: global singleton state, async path explicitly disabled as unreliable, engine/resource lifetime is intricate, and the erratum workaround changes all MMIO semantics on some SoCs.
