# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/imx-vdoa.c

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/imx-vdoa.c`
- Purpose: platform driver and exported helper API for the i.MX6 VDOA block, used as a simple DMA-backed video data reordering/conversion engine.
- Important symbols: `struct vdoa_data` holds device-global MMIO/clock/current context; `struct vdoa_ctx` tracks one client’s completion and configured queue data; exported entry points are `vdoa_context_create`, `vdoa_context_configure`, `vdoa_device_run`, `vdoa_wait_for_completion`, `vdoa_context_destroy`.
- Dependencies: Linux platform/IRQ/clock/DMA APIs, V4L2 pixel format constants, and the local public header `imx-vdoa.h`.
- Integration role: higher media drivers can create a context, validate/configure dimensions and output format, submit one transfer by source/destination DMA address, and wait for IRQ-driven completion.
- Risks: the engine is effectively single-flight because `vdoa->curr_ctx` is global and `vdoa_device_run()` waits for any previous context. There is no explicit locking around `curr_ctx`. `vdoa_context_configure()` only accepts `YUYV` and `NV12`, but `vdoa_device_run()` also contains `NV21` handling, so visible format support is inconsistent.
- Study notes: source format assumptions are hard-coded: source stride is `width`, source size is padded luma plus half-sized chroma, so the input layout is fixed even though only destination format is validated here.
