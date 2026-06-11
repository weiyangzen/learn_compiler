# Research: sources/bpf-next/drivers/gpio/gpio-lpc32xx.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-lpc32xx.c`
- Purpose: multi-bank LPC32xx GPIO driver covering normal GPIO banks plus special P3 input-only and output-only groups.
- Important symbols/configuration: six statically defined `lpc32xx_gpio_chip` instances represent `gpio_p0`, `gpio_p1`, `gpio_p2`, `gpio_p3`, `gpi_p3`, and `gpo_p3`; helper macros capture irregular P3 input bit mapping; bank-specific direction/get/set functions reflect hardware asymmetry.
- Dependencies/integration: OF platform driver (`nxp,lpc3220-gpio`); all banks share one MMIO resource and are individually registered.
- Risks/study notes: `to_irq()` stubs all return `-ENXIO`, so no interrupt integration is present; probe ignores return values from `devm_gpiochip_add_data()`; several chips have fixed bases, so global numbering is static and non-dynamic.
