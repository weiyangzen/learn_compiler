## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-core.c`

- Purpose: shared UniPhier pinctrl core that turns SoC-specific `uniphier_pinctrl_socdata` tables into Linux pinctrl, pinconf, pinmux, GPIO-mux, and suspend/resume behavior.
- Important symbols: `uniphier_pinctrl_priv` owns `pctldesc`, `pctldev`, `regmap`, `socdata`, and saved register regions; `uniphier_pctlops`, `uniphier_confops`, and `uniphier_pmxops` expose the Linux pinctrl API; register bases like `UNIPHIER_PINCTRL_PINMUX_BASE`, `...DRVCTRL_BASE`, `...PUPDCTRL_BASE`, `...IECTRL_BASE` define the MMIO layout.
- Pin configuration flow: `uniphier_conf_get_drvctrl_data()` decodes per-pin `drv_data` into register/shift/mask plus allowed strength tables; bias getters/setters use `pupdctrl`; input-enable getters/setters use `iectrl` and honor `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`; group config just iterates pins in the selected group.
- Pinmux flow: `uniphier_pmx_set_one_mux()` always tries input-enable first, skips writes for dedicated pins (`muxval < 0`), and handles two hardware layouts depending on `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`; that cap also requires a write to `UNIPHIER_PINCTRL_LOAD_PINMUX` after mux restore/update.
- Dependencies/integration: relies on kernel `regmap`, `syscon_node_to_regmap()`, OF parent lookup, Linux pinctrl core helpers, and local helpers from `pinctrl-uniphier.h` to decode encoded pin metadata; SoC drivers only need to provide tables and call `uniphier_pinctrl_probe()`.
- Risks/study notes: many unsupported states use `BUG()`, so bad enum encoding is fatal; drive-strength set rounds down to the greatest supported value `<=` request rather than requiring exact match; non-per-pin input-enable blocks disabling shared-enable pins; suspend state coverage is table-derived in `uniphier_pinctrl_pm_init()`, so wrong pin metadata can silently omit restore regions.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld11.c`

- Purpose: LD11 SoC description layer. It is almost entirely declarative: pin metadata, mux groups, function-to-group mapping, GPIO mux policy, and the platform driver wrapper.
- Important symbols/configuration: `uniphier_ld11_pins[]` encodes each pin’s input-enable presence, drive-control index/type, pull-control index, and pull direction through `UNIPHIER_PINCTRL_PIN`; `uniphier_ld11_groups[]` mixes peripheral groups and `UNIPHIER_PINCTRL_GROUP_GPIO(...)` GPIO ranges; `uniphier_ld11_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.
- Dependencies: consumes the common core via `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`; depends on local macros from `pinctrl-uniphier.h` to build `group`, `function`, and `pin` tables.
- Integration role: binds `compatible = "socionext,uniphier-ld11-pinctrl"` and supplies the SoC table the core uses for runtime register math, group enumeration, and GPIO request muxing.
- GPIO behavior: `uniphier_ld11_get_gpio_muxval()` reserves special mux values for XIRQ aliases (`13` for offsets 132/135, `14` for offsets 120-143, else `15`), so GPIO mode is not uniform across all ranges.
- Risks/study notes: the visible `spi1_*` group references pins `169-172`, but the visible pin table ends at pin `166`; if that is not resolved elsewhere, group/pin consistency would be a concrete risk. More generally, this file’s correctness depends on large hand-maintained parallel arrays staying aligned.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld20.c`

- Purpose: LD20 SoC-specific pinctrl data for a richer mux matrix than LD11, including more audio paths, four USB ports, RGMII/RMII Ethernet, SD, and more SPI variants.
- Important symbols/configuration: `uniphier_ld20_pins[]` heavily uses `UNIPHIER_PIN_DRV_3BIT` for many pins, enabling the core’s 3-bit drive-strength handling; `uniphier_ld20_groups[]` includes both peripheral groups and three GPIO ranges; `uniphier_ld20_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.
- Dependencies: same shared core path as other SoCs; the per-pin drive/pull/input-enable data is consumed by core helpers like `uniphier_conf_get_drvctrl_data()` and `uniphier_conf_pin_input_enable()`.
- Integration role: maps `compatible = "socionext,uniphier-ld20-pinctrl"` to a fully populated `socdata` object; function tables such as `aout1_groups`, `ether_rgmii_groups`, `spi{0,1,2,3}_groups` determine which named DT mux functions the core exposes.
- GPIO behavior: `uniphier_ld20_get_gpio_muxval()` matches LD11’s IRQ alias policy, again using mux `13` for offsets `132/135`, `14` for offsets `120-143`, and `15` otherwise.
- Risks/study notes: many groups share pins with different muxvals (`aout1` vs `aout1b`, `hscin*`, `ether_rgmii` vs `ether_rmii`), so conflicts are table-driven and easy to regress. This file is a good example of the core’s expectation that pin numbers, muxvals, and function-group name strings all stay manually synchronized.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld4.c`

- Purpose: older LD4 SoC pinctrl description with broad peripheral coverage and a more irregular GPIO/XIRQ mapping model.
- Important symbols/configuration: `uniphier_ld4_pins[]` mixes normal pins, dedicated pins, fixed-strength I2C/video pins, and older-style literal input-enable indices; `uniphier_ld4_pindata` sets `.caps = 0`, meaning no per-pin input-enable and no separate debug mux handling.
- Dependencies: uses the generic core plus the `UNIPHIER_PINCTRL_*` table macros; because `.caps = 0`, the core will treat `iectrl` as shared indices and refuse per-pin disable operations on shared input-enable lines.
- Integration role: provides groups for `emmc`, `ether_mii/rmii`, `nand`, `sd`, `spi0`, `system_bus`, multiple UART variants, and USB alternatives; `builtin_platform_driver()` makes it an early built-in platform driver.
- GPIO behavior: `gpio_range_pins[]` is dense and aliases both normal ports and XIRQ lines; `uniphier_ld4_get_gpio_muxval()` uses a switch with different return values for regular ports, XIRQ0/12/15, and a default case, so GPIO mode semantics are more specialized than later SoCs.
- Risks/study notes: the file uses raw numeric `iectrl` values and several alias-heavy mappings, which makes it harder to audit than later PERPIN_IECTRL SoCs. `system_bus` also mixes normal muxed pins with dedicated `-1` mux entries, which is worth tracing when reading boot/NOR/NAND interactions.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld6b.c`

- Purpose: LD6b SoC pinctrl description with a very large pin space, including an explicit `adinter` function for “Achip-Dchip interconnect”.
- Important symbols/configuration: `uniphier_ld6b_pins[]` contains many `UNIPHIER_PIN_DRV_FIXED8` pins, fixed pull settings like `UNIPHIER_PIN_PULL_UP_FIXED` on SD data lines, and a large A/D-prefixed block; `uniphier_ld6b_groups[]` includes `adinter`, Ethernet, NAND, SD, SPI, system bus, UART alternatives, USB, and two GPIO ranges.
- Dependencies: feeds the same core and local macro layer; `.caps = 0`, so shared/non-per-pin input-enable behavior from the core applies here too.
- Integration role: `uniphier_ld6b_get_gpio_muxval()` treats GPIO offsets `120-143` as XIRQ aliases and returns `14`, with comment stating XIRQ0-23 alias PORT150-177; that policy is part of how GPIO requests get a usable mux value from the core.
- Risks: the data model is especially large and alias-heavy, so accidental divergence between `gpio_range*`, XIRQ aliases, and the declared pin list is a practical maintenance risk. Fixed-strength/fixed-pull pins also mean some pinconf requests will appear to succeed without register writes because the core treats them as constant capabilities.
- Study notes: this file is a good stress case for understanding the core’s distinction between muxable pins, dedicated pins (`muxval < 0`), and fixed electrical characteristics encoded only in `drv_data`.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-nx1.c`

- Purpose: NX1 SoC pinctrl table for a smaller, cleaner pin set centered on SD/eMMC, Ethernet, UART/SPI/I2C, GPIO, USB, and six external IRQs.
- Important symbols/configuration: `uniphier_nx1_pins[]` uses `UNIPHIER_PIN_DRV_3BIT` for many GPIO/UART/SPI/USB pins and `UNIPHIER_PIN_DRV_2BIT` for SD/eMMC/Ethernet data pins; `uniphier_nx1_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.
- Dependencies: same shared core path; fixed-I2C and HDMI-DDC pins rely on the core’s fixed-drive/fixed-pull handling instead of writable drive/pull registers.
- Integration role: declares function groups for `emmc`, `ether_rgmii/rmii`, `i2c0-6`, `sd`, `spi0/1`, `uart0-3`, and `usb0/1`; GPIO exposure is split into five ranges, including one range for ordinary PORT12x and another for the same pins as XIRQ0-5 aliases.
- GPIO behavior: `uniphier_nx1_get_gpio_muxval()` returns `14` for offsets `>= 120` and `15` otherwise, matching the visible design where `gpio_range4` reuses pins `58-63` as IRQ aliases.
- Risks/study notes: `emmc_muxvals[]` and `emmc_dat8_muxvals[]` are all `-1`, so those pins are treated as dedicated by the core’s mux path; that is intentional-looking but worth remembering when comparing with SoCs that actively program eMMC mux values. The duplicated PORT/XIRQ exposure is another area where consumer code must know which logical name it wants.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pro4.c`

- Purpose: Pro4 SoC pinctrl description for a very large pin matrix, including system bus, NAND/eMMC/SD/SD1, multiple Ethernet modes, many multimedia/video/audio pins, USB, and a broad GPIO space.
- Important symbols/configuration: `uniphier_pro4_pins[]` spans 329 named pins and mixes normal 1-bit/2-bit drive control with `DRV_NONE`, fixed4, and fixed5 pins; `uniphier_pro4_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`, which makes the core use the alternate mux-register packing and `LOAD_PINMUX` strobe.
- Dependencies: strongly coupled to the core’s special DBGMUX handling in `uniphier_pmx_set_one_mux()` and suspend/resume restore path, plus the shared table-building macros from `pinctrl-uniphier.h`.
- Integration role: exposes multiple Ethernet personalities (`ether_mii`, `ether_rgmii`, `ether_rmii`, `ether_rmiib`), two SD controllers (`sd`, `sd1`), many system-bus chip-select variants, UART3 subgroups, and one large GPIO range; binds `compatible = "socionext,uniphier-pro4-pinctrl"`.
- GPIO behavior: `uniphier_pro4_get_gpio_muxval()` returns `2` for GPIO offsets `134-140` (XIRQ14-20) and `7` otherwise, showing that Pro4’s GPIO mode uses a different mux numbering scheme from LD/NX families.
- Risks/study notes: this is the clearest example of why the core separates SoC data from logic; nearly all behavior is table-driven. It also has the highest maintenance risk because pin lists, GPIO aliases, function-group strings, and mux values are all large hand-authored parallel structures, and the DBGMUX-separate cap means mux bugs can be hardware-layout-specific.
