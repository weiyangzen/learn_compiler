# Research: sources/bpf-next/arch/arm/mach-omap1/dma.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/dma.c`
Purpose: OMAP1 system DMA platform setup and register-access backend for the generic OMAP DMA engine. Important symbols: `reg_map[]`, `dma_write()/dma_read()`, `omap1_clear_lch_regs()`, `omap1_clear_dma()`, `configure_dma_errata()`, `omap1xxx_sdma_map[]`, `dma_plat_info`, and `omap1_system_dma_init()`. Dependencies: OMAP DMA core headers/types, platform-device APIs, IO mapping, SoC detection. Integration role: instantiates an `omap_dma_system` device with register/errata callbacks and separately registers the DMA-engine device. Risks/study notes: very low-level register layout knowledge is encoded here; dual-device registration is non-obvious and resource ownership must be followed carefully.
