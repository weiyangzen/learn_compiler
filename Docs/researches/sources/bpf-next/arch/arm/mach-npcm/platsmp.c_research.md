# Research: sources/bpf-next/arch/arm/mach-npcm/platsmp.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-npcm/platsmp.c`
Purpose: SMP bring-up support for NPCM7xx Cortex-A9. Important symbols: `NPCM7XX_SCRPAD_REG`, `npcm7xx_smp_boot_secondary()`, `npcm7xx_smp_prepare_cpus()`, `npcm7xx_smp_ops`, `CPU_METHOD_OF_DECLARE`. Dependencies: GCR DT node for scratchpad boot address, SCU DT node for coherency, `dsb_sev()` wakeup signaling. Integration role: writes the physical secondary startup address where Boot ROM will read it, then enables SCU before SMP. Risks/study notes: no explicit secondary reset release is visible here, so firmware/hardware must react to the scratchpad + SEV convention; OF node refs are not always released on all paths.
