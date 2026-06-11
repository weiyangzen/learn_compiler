# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-fimc.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-fimc.h`
- Purpose: register definition header for the Exynos FIMC imaging/scaler interface, including DMA, scaling, rotation/flip, offsets, capture, and writeback-related sysreg bits.
- Important symbols: large register map for source/target sizing, DMA address banks, scaler ratios, input/output offsets, DMA tiling modes, image effects, and multi-buffer address selection; helper macros like `EXYNOS_CIOYSA(x)`/`EXYNOS_CIIYSA(x)` abstract ping-pong buffer register layout.
- Integration role: this is the low-level ABI for any FIMC-based DRM/IPP driver code to program capture/scaling/writeback pipelines.
- Risks/study notes: many macros are raw shifts with little masking; some fields and names look typo-prone (`CIWDOFST2_WINVEROFST2_MASK` shares the high-bit shift of HOR), so driver code must be audited alongside the hardware manual; the header also encodes writeback sysreg bits, not just block-local MMIO.
