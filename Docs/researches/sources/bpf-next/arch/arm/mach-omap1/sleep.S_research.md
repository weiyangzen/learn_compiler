# Research: sources/bpf-next/arch/arm/mach-omap1/sleep.S

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/sleep.S`
Purpose: SRAM-resident low-level suspend/resume assembly for OMAP1510 and OMAP16xx. Important symbols: `omap1510_cpu_suspend`, `omap1610_cpu_suspend`, exported size symbols, direct use of PM constants from `pm.h`. Dependencies/integration: copied into SRAM by PM code, receives saved `ARM_IDLECT1/2` values from C, manipulates EMIFS/EMIFF and CPU idle instructions directly. Risks/study notes: assembly embeds variant-specific errata handling and hardcoded nop delays; `pm.h` offsets and register meanings are effectively an ABI for this code.
