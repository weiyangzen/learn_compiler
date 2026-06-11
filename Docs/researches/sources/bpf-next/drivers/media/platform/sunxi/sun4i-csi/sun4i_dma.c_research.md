# Research: sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_dma.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_dma.c`
Implements VB2 queueing, scratch-buffer fallback, IRQ-driven double-buffer flipping, and V4L2 device registration for Sun4i CSI capture. Important symbols: `sun4i_csi_buffer_fill_slot/all`, `sun4i_csi_start_streaming`, `sun4i_csi_irq`, and `sun4i_csi_dma_register`; it allocates a coherent scratch buffer when the queue underruns, programs per-plane DMA addresses, and marks completed buffers with sequence/timestamp. Dependencies: VB2 DMA-contig, V4L2 queue ops, hardware buffer/interrupt registers, and the upstream subdev `s_stream` call. Risks: startup error paths are subtle, scratch-buffer use hides underruns instead of surfacing them, and width programming uses `fmt.width * 2`, which is format-specific and worth cross-checking against hardware docs.
