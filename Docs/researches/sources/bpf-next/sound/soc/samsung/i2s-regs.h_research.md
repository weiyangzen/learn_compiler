# Research: sources/bpf-next/sound/soc/samsung/i2s-regs.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/i2s-regs.h`
Purpose: raw register and bitfield definitions for Samsung I2S/IP variants. Key symbols: offsets `I2SCON`..`I2SFSTA`, control bits `CON_*`, mode bits `MOD_*`, Exynos-specific shift/mask variants, PSR/FIC/AHB helpers, and `I2SSIZE_*`. Dependencies/integration: core programming contract for `i2s.c` and `idma.c`. Risks/study notes: multiple SoC generations reuse the same register names with different bit positions, so `i2s.c` must pair them with the right `variant_regs`.
