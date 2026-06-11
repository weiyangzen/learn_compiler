# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-video.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-video.c`
- Purpose: CRU DMA engine, V4L2 video node, buffer queueing, IRQ completion, and image-conversion programming.
- Important symbols: register access wrappers use enum-indexed offsets from `rzg2l-cru-regs.h`; `queue_buf[]` tracks which userspace buffer is assigned to each hardware memory bank; `scratch`/`scratch_phys` provide a drop-frame fallback when no queued buffer exists.
- Core flow: `rzg2l_cru_start_streaming_vq()` powers hardware, allocates scratch DMA, and starts the upstream pipeline; `rzg2l_cru_start_image_processing()` initializes CRU registers and AXI/image-conversion state; IRQ handlers (`rzg2l_cru_irq`, `rzg3e_cru_irq`) retire the completed slot and refill it from `buf_list`.
- Dependencies/integration: depends on IP subdev active format, CSI-2 frame descriptors for virtual channel selection, vb2 contiguous DMA, runtime PM, media pipeline start/stop, and SoC hooks in `cru->info`.
- Risks: state machine spans userspace queueing, media pipeline calls, CRU IRQs, and scratch-buffer fallback; stopping waits on FIFO/AXI drain with short retry loops; `rzg2l_cru_get_virtual_channel()` and `rzg2l_cru_ip_get_src_fmt()` both depend on remote/subdev state correctness.
- Study notes: start with `rzg2l_cru_dma_register()` and `rzg2l_cru_start_streaming_vq()`, then trace slot lifecycle through `rzg2l_cru_fill_hw_slot()` and the IRQ handler for the chosen SoC.
