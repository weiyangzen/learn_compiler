# Research: sources/bpf-next/drivers/irqchip/irq-ath79-misc.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ath79-misc.c`
- Purpose: DT-initialized chained IRQ controller for Atheros AR71xx/AR724x/AR913x “MISC” interrupts, exposing 32 child IRQs behind one parent line.
- Important symbols: `ATH79_MISC_IRQ_COUNT`, `ATH79_MISC_PERF_IRQ`, exported `get_c0_perfcount_int()`, per-SoC init hooks `ar7100_misc_intc_of_init()` and `ar7240_misc_intc_of_init()`.
- Core flow: `ath79_misc_irq_handler()` reads status and enable, reports spurious parent interrupts when no bit is pending, then dispatches each set bit via `generic_handle_domain_irq()`. `misc_map()` binds children to `handle_level_irq`.
- HW behavior differences: AR7100 uses `irq_mask_ack = ar71xx_misc_irq_mask` while AR7240 provides real status clearing via `ar724x_misc_irq_ack()`. The shared `ath79_misc_irq_chip` is mutated at init time, so behavior depends on compatible string.
- Dependencies/integration: relies on OF mapping (`irq_of_parse_and_map`, `of_iomap`), linear irqdomain, and chained parent registration. Child chip data is the MMIO base.
- Risks/study notes: no cleanup on `irq_domain_create_linear()` failure path after `of_iomap`; status clearing semantics differ by SoC; direct `__raw_*` access means ordering is only handled by explicit readback flushes.
