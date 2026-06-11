# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld4.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld4.c`

- Purpose: older LD4 SoC pinctrl description with broad peripheral coverage and a more irregular GPIO/XIRQ mapping model.
- Important symbols/configuration: `uniphier_ld4_pins[]` mixes normal pins, dedicated pins, fixed-strength I2C/video pins, and older-style literal input-enable indices; `uniphier_ld4_pindata` sets `.caps = 0`, meaning no per-pin input-enable and no separate debug mux handling.
- Dependencies: uses the generic core plus the `UNIPHIER_PINCTRL_*` table macros; because `.caps = 0`, the core will treat `iectrl` as shared indices and refuse per-pin disable operations on shared input-enable lines.
- Integration role: provides groups for `emmc`, `ether_mii/rmii`, `nand`, `sd`, `spi0`, `system_bus`, multiple UART variants, and USB alternatives; `builtin_platform_driver()` makes it an early built-in platform driver.
- GPIO behavior: `gpio_range_pins[]` is dense and aliases both normal ports and XIRQ lines; `uniphier_ld4_get_gpio_muxval()` uses a switch with different return values for regular ports, XIRQ0/12/15, and a default case, so GPIO mode semantics are more specialized than later SoCs.
- Risks/study notes: the file uses raw numeric `iectrl` values and several alias-heavy mappings, which makes it harder to audit than later PERPIN_IECTRL SoCs. `system_bus` also mixes normal muxed pins with dedicated `-1` mux entries, which is worth tracing when reading boot/NOR/NAND interactions.
