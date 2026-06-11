# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i-rotate.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i-rotate.h`
Provides register definitions, supported hardware format IDs, size limits, and context/device state for the rotate engine. Important symbols: `ROTATE_GLB_CTL_*`, address/pitch registers, format IDs, `rotate_ctx` with flip/rotation controls, and `rotate_dev` with V4L2 mem2mem plus clock/reset resources. Study note: only low 32-bit DMA address registers are effectively used in the implementation.
