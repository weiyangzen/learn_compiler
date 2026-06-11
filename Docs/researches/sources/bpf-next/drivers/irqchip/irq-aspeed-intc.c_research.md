# Research: sources/bpf-next/drivers/irqchip/irq-aspeed-intc.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-aspeed-intc.c`
- Purpose: Aspeed AST2700 interrupt controller driver providing a 32-input chained irqchip with explicit enable/status registers.
- Important symbols: `struct aspeed_intc_ic`, handler `aspeed_intc_ic_irq_handler()`, chip ops `aspeed_intc_irq_mask()` / `unmask()`, linear-domain map helper.
- Dependencies/integration: uses two raw spinlocks, DT with potentially multiple parent IRQs, MMIO status clear semantics, and standard chained IRQ dispatch.
- Behavior notes: top-half holds `gic_lock` while iterating pending bits and writing back status clears; mask/unmask update a shared enable register under `intc_lock`.
- Risks/study notes: mask/unmask read the enable register before taking `intc_lock`, so read-modify-write atomicity deserves scrutiny; each parent IRQ gets the same chained handler attached.
