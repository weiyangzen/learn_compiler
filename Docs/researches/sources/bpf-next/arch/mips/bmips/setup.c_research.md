# Research: sources/bpf-next/arch/mips/bmips/setup.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bmips/setup.c`
Purpose: DT-driven generic BMIPS boot/setup with firmware CFE init, SoC quirks, DT selection, timer frequency, and optional CBR override from DT. Important symbols: `bmips_quirk_list`, `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `bcm63xx_fixup_cpu1()`, `bmips_init_cfe()`. Dependencies: BMIPS CPU/SMP helpers, CFE API, OF flat tree, memblock, DT properties such as `mips-hpt-frequency` and `brcm,bmips-cbr-reg`. Integration: central generic BMIPS bring-up path. Risks/study notes: several quirks forcibly disable SMP or relocate exception vectors; DT-provided CBR is sanity-checked against DRAM to avoid aliasing disasters.
