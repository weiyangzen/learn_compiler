# Research: sources/bpf-next/arch/mips/bcm63xx/cpu.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/cpu.c`
Purpose: detect BCM63xx CPU variant, register base table, IRQ table, clock, and RAM size. Important symbols: exported `bcm63xx_regs_base`, `bcm63xx_irqs`, `bcm63xx_cpu_id`, helpers `detect_cpu_clock()` and `detect_memory_size()`, `bcm63xx_cpu_init()`. Dependencies: BMIPS CPU type/PRID, many SoC register fields, low-level MMIO accessors. Integration: foundational early init used before almost every other BCM63xx file. Risks/study notes: register decoding is SoC/revision specific and panics on unknown IDs; memory sizing formulas depend on chipset-specific SDRAM/MEMC layouts.
