# Research: sources/bpf-next/arch/mips/rb532/irq.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/irq.c`
- Purpose: interrupt-controller implementation for the RC32434-based RB532 platform, including GPIO IRQ polarity control.
- Key symbols: `struct intr_group intr_group[]`, `rb532_enable_irq()`, `rb532_disable_irq()`, `rb532_mask_and_ack_irq()`, `rb532_set_type()`, `rc32434_irq_type`, `arch_init_irq()`, `plat_irq_dispatch()`.
- Dependencies/integration: uses fixed group masks and KSEG1-mapped controller registers, ties GPIO-trigger configuration into `rb532_gpio_set_ilevel/istat()`, and installs `handle_level_irq` for all platform IRQs.
- Risks/study notes: dispatch chooses one highest-priority pending source via `fls()`, so simultaneous interrupts are serviced one at a time by repeated exceptions. GPIO type-setting only supports the small mapped GPIO subset and only level-high/level-low.
