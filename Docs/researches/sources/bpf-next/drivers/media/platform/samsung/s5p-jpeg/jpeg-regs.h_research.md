# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-regs.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-regs.h`
- Purpose: pure register/bitfield ABI header for the Samsung JPEG block, covering three hardware families: S5PC210, Exynos4x12, and Exynos3250.
- Important symbols: register offsets like `S5P_JPGMOD`, `EXYNOS4_JPEG_CNTL_REG`, `EXYNOS3250_JPGMOD`; format/subsampling selectors; interrupt status/enable bits; DMA base/stride/offset registers; RGB<->YCbCr coefficient constants for Exynos3250.
- Dependencies/integration: consumed by the JPEG driver implementation to program MMIO registers; this file is effectively the hardware contract layer, so numeric values must match silicon/firmware expectations exactly.
- Risks/study notes: the header mixes multiple generations with overlapping concepts but different layouts/bit positions; many helpers are macro-generated (`*_SHIFT`, `*_MASK`, table address macros), so version confusion is the main maintenance hazard.
