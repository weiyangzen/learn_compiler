# Research: sources/bpf-next/drivers/gpio/gpio-sifive.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sifive.c`
- Purpose: SiFive GPIO driver using `gpio_generic_chip` for data/direction and a hierarchical parent-IRQ model with one parent IRQ per GPIO line.
- Important symbols/config: `SIFIVE_GPIO_*` registers for rise/fall/high/low enable/pending, `trigger[]`, `irq_state`, `sifive_gpio_set_ie()`, `child_to_parent_hwirq()`.
- Dependencies/integration: MMIO wrapped in regmap, parent IRQ domain derived from the first discovered IRQ, `gpio_irq_chip` set up as hierarchical (`parent_domain` + `child_to_parent_hwirq`).
- Risks: effective `ngpio` equals the number of successfully probed IRQs, so a partial IRQ listing reduces exposed GPIO count; IRQ enable path forcibly switches the line to input; pending bits for all trigger classes are always cleared on enable/EOI.
- Study notes: the driver supports simultaneous edge and level trigger bits in hardware, but flow handling is mostly delegated upward through parent IRQ helpers.
