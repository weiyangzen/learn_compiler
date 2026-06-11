# Research: sources/bpf-next/drivers/media/platform/renesas/renesas-ceu.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/renesas-ceu.c`
- Purpose: capture-only V4L2 driver for the Renesas CEU camera interface, bridging an async-discovered parallel sensor subdevice to a DMA capture node.
- Important symbols: `struct ceu_device` owns async-subdev state, capture queue, active buffer, and current pixel format; `struct ceu_mbus_fmt` maps sensor bus codes to CEU ordering bits; `ceu_fmt_list[]` enumerates CEU output layouts.
- Core flow: async notifier binds camera subdevices, `ceu_init_mbus_fmt()` chooses a YUYV-family media-bus input the CEU can consume, `ceu_set_fmt()` configures sensor and local format, `ceu_start_streaming()` arms CEU + sensor, and `ceu_irq()` rotates buffers frame by frame.
- Dependencies/integration: uses V4L2 async subdev framework, `vb2_dma_contig`, runtime PM, DT graph or platform-data sensor description, and subdev pad operations for format/frame-size/frame-interval negotiation.
- Risks: no scaler support, so format/path relies on sensor accepting requested size; IRQ error handling returns active and queued buffers but leaves capture-list traversal under lock; `ceu_start_streaming()` error unwinding appears to mark `ceudev->active` repeatedly inside the queued-buffer loop instead of each queued buffer.
- Study notes: the main design split is “sensor media-bus format” vs “CEU memory format”; start with `ceu_init_mbus_fmt()`, `__ceu_try_fmt()`, `ceu_hw_config()`, then IRQ-driven buffer turnover.
