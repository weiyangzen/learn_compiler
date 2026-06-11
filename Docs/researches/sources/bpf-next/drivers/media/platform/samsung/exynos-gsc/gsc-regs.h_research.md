# Research: sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-regs.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-regs.h`
Purpose: hardware register map and bitfield macros for the G-Scaler block. Important symbols/configuration: offsets for control, IRQ, geometry, scaler ratios, and Y/Cb/Cr base address tables; format/path/rotation constants such as `GSC_IN_ROT_*`, `GSC_OUT_YUV420_2P`, and `GSC_ENABLE_SFR_UPDATE`. Dependencies: consumed by `gsc-regs.c` and indirectly any code that uses those helpers. Integration role: ABI-like contract between driver code and G-Scaler MMIO layout. Risks/study notes: several macro names contain preserved typos like `OEDER`; width/height macros do not mask inputs, so range enforcement must happen before register writes.
