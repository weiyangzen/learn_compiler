# Research: sources/bpf-next/arch/mips/bcm63xx/prom.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/prom.c`
Purpose: very early BCM63xx PROM code: cache CBR, detect CPU, stop watchdog, gate off clocks, run board early init, and prepare SMP boot quirks. Important symbols: `prom_init()`, watchdog stop writes, `register_bmips_smp_ops()`, special CPU1 wake/revector path. Dependencies: CPU init, board PROM init, BMIPS SMP helpers, SoC clock-control masks. Integration: first-stage boot file before `plat_mem_setup()`. Risks/study notes: this aggressively disables hardware clocks early; SMP handling is intentionally partial/quirky and disables SMP for some chips.
