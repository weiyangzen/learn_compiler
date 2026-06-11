# Research: sources/bpf-next/drivers/gpio/gpio-visconti.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-visconti.c`
- Purpose: Toshiba Visconti memory-mapped GPIO driver with hierarchical IRQ support for up to 16 interrupt-capable lines.
- Important symbols/config: register set around `GPIO_DIR`, `GPIO_IDATA`, `GPIO_ODATA`, `GPIO_INTMODE`; `BASE_HW_IRQ` maps child GPIO IRQs 0..15 onto parent GIC IRQs 24..39.
- Dependencies: `gpio_generic_chip`, OF IRQ parent lookup/domain discovery, hierarchical irqdomain callbacks, spinlock-protected register updates.
- Integration role: probe maps registers, finds parent IRQ domain from DT, initializes a generic gpiochip, then wires `gpio_irq_chip` methods for child-to-parent hwirq translation and fwspec population.
- Risks/study notes: `visconti_gpio_irq_set_type()` programs both local polarity/mode and parent type; both `IRQ_TYPE_LEVEL_HIGH` and `IRQ_TYPE_LEVEL_LOW` propagate as parent level-high while local `GPIO_ODATA` selects polarity; only first 16 GPIOs are IRQ-capable.
