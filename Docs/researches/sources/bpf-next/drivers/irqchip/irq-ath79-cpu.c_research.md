# Research: sources/bpf-next/drivers/irqchip/irq-ath79-cpu.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ath79-cpu.c`
- Purpose: Atheros/MIPS CPU interrupt dispatcher with optional DDR write-buffer flush association per interrupt line.
- Important symbols: `irq_wb_chan[]`, `plat_irq_dispatch()`, `ar79_cpu_intc_of_init()`, `ath79_cpu_irq_init()`.
- Dependencies/integration: hooks the MIPS low-level dispatch path, calls `ath79_ddr_wb_flush()` before servicing certain IRQs, and delegates base controller init to `mips_cpu_irq_of_init()` / `mips_cpu_irq_init()`.
- Behavior notes: DT properties `qca,ddr-wb-channels` and `qca,ddr-wb-channel-interrupts` populate the flush-channel lookup; dispatch services all pending cause bits from highest to lowest.
- Risks/study notes: `irq_wb_chan` is initialized with unsigned `-1` sentinels, so comparisons rely on wraparound semantics; this file is platform glue, not a standalone irqdomain driver.
