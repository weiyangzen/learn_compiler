# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.c`
- Purpose: low-level MMIO programming helpers for the FIMC-LITE camera host interface.
- Important symbols: reset/IRQ helpers (`flite_hw_reset()`, `flite_hw_clear_pending_irq()`), source/output programming (`flite_hw_set_source_format()`, `flite_hw_set_camera_bus()`, `flite_hw_set_output_dma()`), buffer-ring helpers (`flite_hw_set_dma_buffer()`, `flite_hw_mask_dma_buffer()`), debug dump.
- Dependencies/config: uses `fimc-lite-reg.h` bitfields, `struct fimc_lite`, source metadata from `exynos-fimc.h`, and V4L2 logging.
- Integration role: isolates register writes from policy logic in `fimc-lite.c`; all start/stop/config-update/IRQ buffer programming flows call into this file.
- Risks: unsupported input pixel code silently falls back to entry 0 after warning; DMA register selection depends on SoC `max_dma_bufs`, so incorrect drvdata can corrupt buffer sequencing.
- Study notes: the hardware differentiates DMA vs ISP output in interrupt masks and DMA enable; crop is programmed as input-window offsets and compose as DMA-window offsets.
