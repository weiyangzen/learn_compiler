# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.h`
- Purpose: register offsets, bit definitions, and helper prototypes for FIMC-LITE hardware access.
- Important symbols: `FLITE_REG_*` macros for source format, global control, DMA format/window, status/IRQ bits, and inline `flite_hw_set_dma_buf_mask()`.
- Dependencies/config: shared by `fimc-lite.c` and `fimc-lite-reg.c`; requires `struct fimc_lite`.
- Integration role: ABI-like hardware contract for MMIO programming; this is the authoritative map for FIMC-LITE register layout in this subset.
- Risks: many fields are raw bit encodings with minimal type safety; call sites must preserve unrelated bits carefully.
- Study notes: note the distinction between IRQ mask bits in `CIGCTRL` where `1` disables an interrupt, and status bits in `CISTATUS`; output buffer address registers scale from single-buffer `CIOSA` to `CIOSAN(n)`.
