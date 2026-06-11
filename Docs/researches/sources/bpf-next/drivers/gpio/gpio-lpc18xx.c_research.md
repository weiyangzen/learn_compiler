# Research: sources/bpf-next/drivers/gpio/gpio-lpc18xx.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-lpc18xx.c`
- Purpose: GPIO driver for NXP LPC18xx/43xx with optional hierarchical GPIO pin interrupt controller support.
- Important symbols/configuration: GPIO data is byte-addressable per pin, while direction is per-port in `LPC18XX_REG_DIR(n)`; `lpc18xx_gpio_pin_ic` models an 8-line separate interrupt block using a hierarchy domain mapped onto NVIC IRQs 32..39; irqchip logic distinguishes level-vs-edge enable registers.
- Dependencies/integration: OF platform driver (`nxp,lpc1850-gpio`); requires enabled clock; optional `"gpio-pin-ic"` resource and IRQ parent domain for pin interrupts.
- Risks/study notes: pin interrupt controller registration is best-effort and probe continues without it; `lpc18xx_gpio_pin_ic_set_type()` only adjusts hardware mode, not child handler type; remove must explicitly drop the created irq domain.
