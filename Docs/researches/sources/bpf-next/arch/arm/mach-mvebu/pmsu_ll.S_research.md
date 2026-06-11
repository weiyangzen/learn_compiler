# Research: sources/bpf-next/arch/arm/mach-mvebu/pmsu_ll.S

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/pmsu_ll.S`
Purpose: low-level resume and workaround assembly for MVEBU power paths. Important symbols: `armada_38x_scu_power_up`, `armada_370_xp_cpu_resume`, `armada_38x_cpu_resume`, SRAM-resident `mvebu_boot_wa_start`/`_end`. Dependencies: generic `cpu_resume`, low-level coherency helpers, `v7_invalidate_l1`, BootROM/PMSU resume register conventions. Integration role: resume entrypoints for cpuidle/suspend and the code blob copied into SRAM to replace problematic BootROM behavior. Risks/study notes: exact instruction layout matters because C code copies the blob and overwrites its last word with a physical register address; any code-size drift affects that ABI.
