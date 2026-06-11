# Research: sources/bpf-next/arch/arm/mach-omap2/mmc.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/mmc.h`
- Purpose: small MMC/MSDI integration header.
- Important symbols: OMAP2420 MMC count/base/size constants, `OMAP4_MMC_REG_OFFSET`, and `omap_msdi_reset()` prototype/stub.
- Integration role: provides old MSDI reset hook and register constants for mach code.
- Study notes: reset hook is only real on `CONFIG_SOC_OMAP2420`.
