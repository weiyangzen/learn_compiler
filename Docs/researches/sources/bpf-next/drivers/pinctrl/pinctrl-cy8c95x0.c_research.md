# Research: sources/bpf-next/drivers/pinctrl/pinctrl-cy8c95x0.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-cy8c95x0.c`
- Purpose: I2C pinctrl/gpio/IRQ driver for Cypress CY8C9520/9540/9560 expanders, including muxed port-register handling, pinconf, PWM-vs-GPIO mode switching, and nested interrupt support.
- Important symbols: `struct cy8c95x0_pinctrl`, `CY8C95X0_*` register map, `CY8C95X0_MUX_REGMAP_TO_OFFSET()`, `cy8c95x0_regmap_{write,update,read}_bits()`, bitmap-based bulk helpers, `cy8c95x0_irq_pending()`, and probe-time sizing of regmap range windows based on 20/40/60 pins.
- Dependencies/integration: uses `regmap` virtual ranges to model registers hidden behind `PORTSEL`, gpiolib bulk ops, pinctrl/pinmux/pinconf, DMI and ACPI quirks for IRQ discovery, optional reset GPIO, and a required `vdd` regulator.
- Behavior notes: the driver compensates for the 4-bit-wide GPORT2 by scattering/gathering bitmaps through `chip->map`; drive-mode registers are write-clear style, so the driver mirrors side effects into the regcache to keep cached state coherent.
- Risks/study notes: `cy8c95x0_irq_setup()` comments that it clears pending IRQ state by reading it, but if `cy8c95x0_irq_pending()` returns true it fails probe with `-EBUSY`; that is worth validating against intended hardware semantics. The regmap indirection and GPORT2 hole are the two core implementation ideas to understand before reading higher-level GPIO paths.
