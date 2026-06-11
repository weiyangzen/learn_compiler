# Research: sources/bpf-next/drivers/media/pci/tw686x/tw686x-video.c

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-video.c`
- Purpose: V4L2/video-buffer implementation for TW686x capture, including format negotiation, buffer lifecycle, per-channel controls, standard/input switching, and DMA backend selection.
- Important symbols/config: three DMA backends via `struct tw686x_dma_ops` (`memcpy`, contiguous, scatter-gather); supported formats are `UYVY`, `RGB565`, `YUYV`; `fps_map`, `tw686x_set_framerate()`, `tw686x_set_standard()`, `tw686x_set_format()` program the chip; queue ops are `tw686x_video_qops`.
- Dependencies/integration: consumes register definitions from `tw686x-regs.h`, shared state from `tw686x.h`, and core channel enable/disable helpers; hooks into vb2 with backend-specific `mem_ops`; `tw686x_video_irq()` is called by the shared IRQ handler in `tw686x-core.c`.
- Risks: queueing/refill is split between `vc->qlock` and device-level DMA state; SG mode has hardware-generation-specific table sharing rules; signal-loss/FIFO-error recovery resets channel state and may drop active buffers; memcpy mode trades safety for CPU/memory overhead.
- Study notes: the file is organized around “how buffers reach hardware” rather than around ioctls; start with `tw686x_video_init()`, then `tw686x_set_format()`, then the backend ops, then `tw686x_video_irq()`.
