# Research: sources/bpf-next/drivers/irqchip/irq-ls1x.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ls1x.c`
- Purpose: Loongson-1 interrupt controller driver using generic-chip infrastructure for 32 local IRQs behind one parent IRQ.
- Important symbols: `struct ls1x_intc_priv`, `ls1x_chained_handle_irq()`, `ls_intc_set_type()`, `ls1x_intc_of_init()`, register constants `LS_REG_INTC_*`.
- Dependencies/integration: OF-only, linear domain with two generic chip types (`IRQ_TYPE_LEVEL_MASK` and `IRQ_TYPE_EDGE_BOTH`), chained from a parent interrupt.
- Risks: domain host data is passed as `NULL` to `irq_domain_create_linear()` and state is instead kept externally in `priv`; `ls_intc_set_type()` performs read-modify-write without locking.
- Study notes: good example of `irq_setup_alt_chip()`-driven trigger switching between preallocated generic chip types.
