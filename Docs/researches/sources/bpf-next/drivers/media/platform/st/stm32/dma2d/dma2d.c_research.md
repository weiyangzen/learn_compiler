# Research: sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d.c`
- Purpose: full V4L2 mem2mem driver for STM32 DMA2D, supporting memory copy, fill, and pixel format conversion operations.
- Important symbols: `formats[]` is the supported userspace format table. `dma2d_ctx` state is configured via `vidioc_try_fmt/s_fmt`, `dma2d_s_ctrl`, and `dma2d_setup_ctrls`. `device_run()` programs the hardware and starts the job; `dma2d_isr()` completes buffers and finishes the m2m job.
- Dependencies: V4L2 mem2mem/vb2, DMA-contig, clocks/IRQ/platform resources, plus the low-level helpers in `dma2d-hw.c`.
- Integration role: exposes a mem2mem video node, negotiates single-plane RGB-family formats, uses simple controls to switch between fill mode (`V4L2_CID_COLORFX_SET_RGB`) and copy/convert mode, and drives the hardware one buffer pair at a time.
- Risks: control validation is minimal; `dma2d_setup_ctrls()` never checks `handler->error`. `get_frame()` maps output type to `cap` and capture type to `out`, which is easy to misread during maintenance. ISR treats `s == 0` like completion, which may hide hardware anomalies. No explicit abort/job_ready ops beyond basic m2m scheduling.
- Study notes: the fast path is `open -> set formats/controls -> queue buffers -> device_run -> dma2d_config_* -> IRQ completion`. Format negotiation is intentionally permissive and clamps unsupported fourccs back to `formats[0]`.
