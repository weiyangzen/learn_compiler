# Research: sources/bpf-next/drivers/media/platform/ti/cal/cal.h

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/cal/cal.h`
- Purpose: shared CAL driver ABI/header for core, video-node, and CAMERARX code. It defines main structs, logging helpers, register accessors, limits, and exported function prototypes.
- Important symbols: `struct cal_dev`, `struct cal_camerarx`, `struct cal_ctx`, `struct cal_dmaqueue`, `struct cal_format_info`, `enum cal_dma_state`, width/height limits, and convenience macros like `cal_dbg`, `ctx_dbg`, `phy_dbg`.
- Dependencies: Linux I/O, locking, waitqueue, V4L2/media/vb2 headers, and bitfield helpers.
- Integration role: establishes the in-memory contract between the platform driver, video-device layer, and PHY code. The DMA queue model here explains how queued/pending/active buffers move across ISR and vb2 callbacks.
- Risks: `CAL_NUM_CSI2_PORTS` is fixed at 2 while contexts allow up to 8, so readers must distinguish PHY count from DMA/context count; `cal_rx_pad_is_source()` uses pad indices directly and assumes the declared source-pad range.
- Study notes: read this first when mapping ownership. `cal_ctx` is the per-video-node state; `cal_camerarx` is the per-PHY state; `cal_dev` owns both.
