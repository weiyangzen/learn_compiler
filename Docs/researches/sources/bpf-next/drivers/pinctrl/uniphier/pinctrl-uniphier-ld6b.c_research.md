# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld6b.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld6b.c`

- Purpose: LD6b SoC pinctrl description with a very large pin space, including an explicit `adinter` function for “Achip-Dchip interconnect”.
- Important symbols/configuration: `uniphier_ld6b_pins[]` contains many `UNIPHIER_PIN_DRV_FIXED8` pins, fixed pull settings like `UNIPHIER_PIN_PULL_UP_FIXED` on SD data lines, and a large A/D-prefixed block; `uniphier_ld6b_groups[]` includes `adinter`, Ethernet, NAND, SD, SPI, system bus, UART alternatives, USB, and two GPIO ranges.
- Dependencies: feeds the same core and local macro layer; `.caps = 0`, so shared/non-per-pin input-enable behavior from the core applies here too.
- Integration role: `uniphier_ld6b_get_gpio_muxval()` treats GPIO offsets `120-143` as XIRQ aliases and returns `14`, with comment stating XIRQ0-23 alias PORT150-177; that policy is part of how GPIO requests get a usable mux value from the core.
- Risks: the data model is especially large and alias-heavy, so accidental divergence between `gpio_range*`, XIRQ aliases, and the declared pin list is a practical maintenance risk. Fixed-strength/fixed-pull pins also mean some pinconf requests will appear to succeed without register writes because the core treats them as constant capabilities.
- Study notes: this file is a good stress case for understanding the core’s distinction between muxable pins, dedicated pins (`muxval < 0`), and fixed electrical characteristics encoded only in `drv_data`.
