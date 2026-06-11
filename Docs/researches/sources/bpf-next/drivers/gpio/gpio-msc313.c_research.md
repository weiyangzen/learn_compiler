# Research: sources/bpf-next/drivers/gpio/gpio-msc313.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-msc313.c`
- Purpose: GPIO driver for MStar/SigmaStar MSC313-family SoCs where each pin has its own byte register; also bridges a subset of GPIO IRQs into the parent GIC domain.
- Important symbols/configuration: large static name/offset tables (`msc313_data`, `ssd20xd_data`); per-pin bits `MSC313_GPIO_IN/OUT/OEN`; parent IRQ translation only for SPI0-related pins in `msc313e_gpio_child_to_parent_hwirq()`.
- Dependencies/integration: built-in OF platform driver; manually allocates a `gpio_chip`; parent IRQ domain is discovered from the DT interrupt parent and connected via `gpio_irq_chip` parent-domain callbacks.
- Risks/study notes: only SPI0 pins are IRQ-capable in visible code; suspend/resume save only output-enable/output-state bits, not full register bytes; input/output direction uses inverted `OEN` semantics.
