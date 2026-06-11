# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-reg.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-reg.h`
- Purpose: register map and helper declarations for the classic FIMC block.
- Important symbols: `FIMC_REG_*` offsets/bitfields for camera source, crop offsets, target format, scaler, DMA, MIPI image format, frame buffer sequencing, and SYSREG writeback bits; inline `fimc_hw_set_dma_seq()`.
- Dependencies/config: included by higher-level FIMC code and `fimc-reg.c`.
- Integration role: defines the hardware-facing ABI for classic FIMC programming and capture/m2m interrupt bookkeeping.
- Risks: substantial use of encoded magic bit patterns; incorrect register composition can cross-couple features like CSC mode, JPEG path, or interlace.
- Study notes: several macros embed range-style enums (`RGB444...RGB888`, etc.) in call sites; watch which fields refer to original frame size versus cropped/real size.
