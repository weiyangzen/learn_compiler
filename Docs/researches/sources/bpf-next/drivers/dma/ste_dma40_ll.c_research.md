# Research: sources/bpf-next/drivers/dma/ste_dma40_ll.c

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/ste_dma40_ll.c`
- Purpose: converts DMA40 channel configuration plus scatterlists into hardware-ready physical or logical linked-list items.
- Important symbols: `d40_log_cfg()`, `d40_phy_cfg()`, `d40_phy_fill_lli()`, `d40_phy_sg_to_lli()`, `d40_log_sg_to_lli()`, `d40_log_lli_lcpa_write()`, `d40_log_lli_lcla_write()`.
- Dependencies: register/bitfield definitions from `ste_dma40_ll.h`, public channel config from `ste_dma40.h`, and DMAengine/scatterlist types.
- Integration role: used by `ste_dma40.c` during descriptor preparation and descriptor loading; this file is the format encoder, not the scheduler.
- Risks: transfer segmentation and width/burst math must stay consistent with the top-level length calculation; physical LLIs require alignment and valid element counts; `d40_width_to_bits()` silently treats unsupported widths as 32-bit; logical fill path uses `BUG_ON()` for oversized ECNT.
- Study notes: physical mode writes real DMA addresses and next-link pointers; logical mode builds LCSP memory images split across LCPA and optional LCLA, with the caller responsible for later linking and DMA sync.
