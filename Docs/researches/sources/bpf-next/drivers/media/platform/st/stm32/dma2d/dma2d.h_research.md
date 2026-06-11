# Research: sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d.h

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d.h`
- Purpose: shared types and public prototypes for the DMA2D driver.
- Important symbols: `enum dma2d_op_mode`, `enum dma2d_cmode`, `enum dma2d_alpha_mode`; `struct dma2d_fmt`; `struct dma2d_frame`; `struct dma2d_ctx`; `struct dma2d_dev`.
- Dependencies: V4L2 device/control headers, platform device support, and the register programming functions implemented in `dma2d-hw.c`.
- Integration role: defines the data model used by both the V4L2 control path and the MMIO programming path.
- Risks: `dma2d_frame` mixes original dimensions, crop metadata, format, alpha/color, and sequencing, but not all fields are used in the visible code yet. `atomic_t num_inst` exists but is unused in this subset.
- Study notes: `cap`, `out`, and `bg` frame slots in `dma2d_ctx` explain how the driver intends to support blending later even though blend handling is still TODO.
