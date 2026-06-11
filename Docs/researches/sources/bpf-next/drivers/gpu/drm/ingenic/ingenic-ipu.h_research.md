# Research: sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-ipu.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-ipu.h`
Purpose: register map and bitfield definitions for the Ingenic IPU block. Important symbols: all `JZ_REG_IPU_*` register offsets, `JZ_IPU_CTRL_*` control bits, format encodings for `JZ_IPU_D_FMT`, per-SoC LUT encodings (`JZ4725B_*`, `JZ4760_*`), and CSC offset/shift constants. Dependencies/integration: consumed directly by `ingenic-ipu.c` for raw MMIO programming through `regmap`. Risks/study notes: this file is effectively the HW ABI; any bad shift/mask corrupts programming. `JZ_IPU_CSC_OFFSET_CHROMA_LSB` and `JZ_IPU_CSC_OFFSET_LUMA_LSB` are both `16`, which looks suspicious and worth validating against hardware docs.
