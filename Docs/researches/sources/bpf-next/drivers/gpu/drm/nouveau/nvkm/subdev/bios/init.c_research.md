# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/init.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/init.c`
Purpose: full interpreter for NVIDIA VBIOS init scripts. Important symbols: execution-state helpers (`init_exec*`), access wrappers (`init_rd32`, `init_wri2cr`, `init_rdauxr`, etc.), table locators (`init_table_`), dozens of opcode handlers, the `init_opcode[]` dispatch table, `nvbios_exec()`, and `nvbios_post()`. Dependencies/integration: ties BIOS tables to live hardware programming across MMIO, VGA CRTC, GPIO, I2C, AUX, PLL, DCB/connector/DP data, and devinit; this is the main BIOS-to-hardware bridge. Risks/study: extremely stateful and version-sensitive; misparsed tables can write arbitrary registers, nested script flow is subtle, and there is at least one suspicious line in `init_zm_reg_indirect()` writing to `addr` instead of `reg`, worth close review.
