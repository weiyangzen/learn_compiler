# Research: sources/bpf-next/drivers/irqchip/irq-owl-sirq.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-owl-sirq.c`
- Purpose: Hierarchical driver for Actions Semi Owl SIRQ external interrupt block, converting SoC-specific external lines into parent GIC SPIs.
- Important symbols: `struct owl_sirq_params` abstracts shared-vs-separate EXTCTL layouts for S500/S700 vs S900; `owl_sirq_{read,write,clear_set}_extctl()` centralize register-field access; `owl_sirq_set_type()` rewrites unsupported low/falling requests into GIC-compatible high/rising parent types.
- Dependencies/config: depends on `FIELD_GET/FIELD_PREP`, raw spinlocks for shared register updates, OF interrupt parsing, and hierarchical irqdomain allocation with `irq_domain_alloc_irqs_parent()`.
- Integration role: each SIRQ line is a child interrupt domain entry whose parent is a GIC SPI named in DT; the driver also programs clock select and line enable/type bits locally.
- Risks: shared-register SoCs need correct field extraction/repacking or unrelated SIRQ lines get clobbered; `irq.args_count` is assumed to be 3 for parent interrupts; pending-bit clearing only happens for edge types, so type mismatches matter.
- Study notes: the driver is a clean reference for “local signal conversion + hierarchical parent remap” patterns, especially when parent hardware cannot represent all local trigger modes.
