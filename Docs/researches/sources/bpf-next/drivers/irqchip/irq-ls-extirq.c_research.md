# Research: sources/bpf-next/drivers/irqchip/irq-ls-extirq.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ls-extirq.c`
- Purpose: Layerscape external IRQ multiplexer that sits above a parent GIC domain and rewrites polarity/edge in an INTPCR register.
- Important symbols: `struct ls_extirq_data`, `ls_extirq_intpcr_rmw()`, `ls_extirq_set_type()`, `ls_extirq_domain_alloc()`, `ls_extirq_parse_map()`, `ls_extirq_probe()`.
- Dependencies/integration: parses DT `interrupt-map` into cached parent `irq_fwspec` entries, then allocates hierarchical child IRQs against those precomputed parent specs.
- Risks: limited to `MAXIRQ=12`; hardware bit numbering differs for LS1021A/LS1043A versus others; driver trusts `interrupt-map` formatting heavily and returns generic `-EINVAL` for many malformed cases.
- Study notes: the notable pattern is pre-parsing firmware interrupt-map into `priv->map[]`, avoiding per-allocation OF walking later.
