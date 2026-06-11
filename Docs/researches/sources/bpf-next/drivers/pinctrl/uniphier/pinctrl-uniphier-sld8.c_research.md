# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-sld8.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-sld8.c`
Purpose: SLD8 SoC-specific pinctrl tables and registration code. Compared with newer UniPhier files, it includes dedicated system-bus pins alongside multiplexed pins.

Important symbols/configuration: `uniphier_sld8_pins[]` defines a mixed namespace: multiplexed PCA/NAND/SD/USB/etc. pins, then “dedicated pins” 136..150 for system bus signals using mux value `-1`. Groups/functions cover `emmc`, Ethernet MII/RMII, `i2c*`, `nand`, `sd`, `spi0`, `system_bus` plus CS lines, `uart*`, `usb*`, and three GPIO ranges. `uniphier_sld8_get_gpio_muxval()` uses a `switch` with special cases for XIRQ offset windows: 120..127 -> `0`, 128..132 and 134..135 -> `14`, default `15`. `caps = 0`.

Dependencies/integration: Standard UniPhier probe path; DT compatible is `socionext,uniphier-sld8-pinctrl`.

Risks/study notes: Dedicated system-bus pins with `-1` mux values rely on the core tolerating “no mux programming” semantics. The GPIO ranges are sparse and reordered; GPIO offset to pin mapping is not intuitive. XIRQ13 is absent from the special-case switch, matching the gap in `gpio_range2_pins[]`, so edge-case IRQ numbering deserves care.
