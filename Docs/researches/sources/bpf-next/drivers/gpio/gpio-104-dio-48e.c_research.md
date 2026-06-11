# Research: sources/bpf-next/drivers/gpio/gpio-104-dio-48e.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-104-dio-48e.c`
- Purpose: ISA GPIO driver for ACCES 104-DIO-48E/24E boards, exposing 48 GPIOs via two i8255 PPIs and also registering an i8254 timer block; module parameters `base[]` and `irq[]` select ISA resources.
- Important symbols/config: custom regmap access tables model sparse port layout and special control ports (`DIO48E_ENABLE_INTERRUPT`, `...COUNTER_TIMER_ADDRESSING`, `...CLEAR_INTERRUPT`); `dio48e_regmap_irqs[]` only maps Port C bit 3 of each PPI as IRQ-capable; probe builds one regmap for GPIO/control space and one for the i8254 window, then registers regmap-IRQ, i8254, and i8255 helpers.
- Dependencies/integration/risk/study notes: depends on `gpio-i8255.h`, I8255/I8254 exported namespaces, ISA core, regmap IRQ, and ioport MMIO mapping; locking is explicit with raw spinlocks because GPIO and PIT share an address window; the unusual enable/disable-by-read/write semantics and precious registers are worth tracing if debugging interrupt masking or timer access races.
