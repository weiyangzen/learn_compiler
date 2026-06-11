# Research: sources/bpf-next/drivers/media/pci/cx25821/cx25821-video.c

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/cx25821-video.c`
Purpose: V4L2 video capture/output implementation for cx25821, handling format negotiation, vb2 queueing, RISC buffer preparation, streaming start/stop, IRQ completion, controls, and device registration per channel. Important symbols: format table, `cx25821_start_video_dma`, `cx25821_video_irq`, vb2 ops, V4L2 ioctl ops, `cx25821_video_register/unregister`. Dependencies/integration: depends on core RISC helpers, Medusa standard/resolution/procamp functions, vb2 DMA-SG memory ops, and per-channel SRAM definitions from `cx25821_dev`. Risks: `dprintk` in the header keys off compile-time `VIDEO_DEBUG` instead of the runtime `video_debug` parameter, output queues skip `vb2_queue_init()`, capture format setting always programs `SRAM_CH00`/decoder 0 rather than the active channel, and output capability bits are broad relative to the visible implementation. Study notes: the critical runtime chain is `vidioc_s_fmt -> buffer_prepare -> buffer_queue -> start_streaming -> video_irq`.
