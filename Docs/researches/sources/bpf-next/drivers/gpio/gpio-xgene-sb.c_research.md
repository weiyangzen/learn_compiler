# Research: sources/bpf-next/drivers/gpio/gpio-xgene-sb.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xgene-sb.c`
- Purpose: AppliedMicro X-Gene standby GPIO driver with a custom hierarchical IRQ domain layered over a parent interrupt controller.
- Important symbols/config: default geometry is 22 GPIOs with IRQ support on 6 lines starting at pin 8; `MPA_GPIO_SEL_LO` and `MPA_GPIO_INT_LVL` are programmed when a line becomes an IRQ.
- Dependencies: `gpio_generic_chip`, irqdomain hierarchy APIs, OF/ACPI support (`acpi_gpiochip_request_interrupts()`), parent IRQ domain derived from `platform_get_irq()`.
- Integration role: probe initializes generic data/set/dir registers, reads optional firmware properties (`apm,irq-start`, `apm,nr-irqs`, `apm,nr-gpios`), creates a child IRQ domain, attaches it to `gc.irq.domain`, and registers the gpiochip.
- Risks/study notes: `xgene_gpio_sb_to_irq()` bounds check uses `gpio > HWIRQ_TO_GPIO(priv, priv->nirq)`, which is easy to misread around inclusive/exclusive range; both-edge requests are collapsed to a parent rising-edge type while local hardware tracks polarity.
