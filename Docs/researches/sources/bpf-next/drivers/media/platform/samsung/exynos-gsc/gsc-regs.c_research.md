# Research: sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-regs.c

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-regs.c`
Purpose: direct MMIO programming helpers for G-Scaler registers. Important symbols: reset/IRQ helpers (`gsc_hw_set_sw_reset()`, `gsc_wait_reset()`, `gsc_hw_set_frm_done_irq_mask()`, `gsc_hw_set_gsc_irq_enable()`), address programming (`gsc_hw_set_input_addr()`, `gsc_hw_set_output_addr()`), format/path/size configuration, scaler programming, rotation, alpha, and SFR shadow update. Dependencies are register definitions/macros from `gsc-regs.h` via `gsc-core.h`, plus format introspection helpers like `is_rgb()` and `is_tiled()`. Integration role: called from `gsc-m2m.c` when a mem2mem job is started or parameters change. Risks/study notes: many helpers follow read-modify-write patterns on shared control registers, so caller locking matters; RGB colorspace selection only distinguishes REC709 vs “other”; output non-DMA path hardwires YUV444 formatting.
