## `sources/bpf-next/drivers/pinctrl/pinctrl-at91.h`
- Purpose: pure register-definition header for AT91/SAMA5/SAM9X60 PIO blocks; no logic, but it defines the ABI the matching driver code uses for MMIO offsets and bitfields.
- Important symbols: `PIO_*` register offsets for enable/disable, input/output state, interrupt, pull-up/down, debounce, mux select, Schmitt trigger, and SoC-specific drive/slew registers like `SAMA5D3_PIO_DRIVER1`, `AT91SAM9X5_PIO_DRIVER1`, `SAM9X60_PIO_SLEWR`.
- Configuration details: aliases such as `PIO_ASR`/`PIO_ABCDSR1` and `PIO_BSR`/`PIO_ABCDSR2` encode hardware variants where the same offsets mean different mux schemes.
- Dependencies/integration: intended to be included by AT91 pinctrl/gpio drivers; consumers must know which SoC variant supports which subset.
- Risks/study notes: variant-specific aliasing is the main trap; using `PIO_ASR` semantics on hardware that expects `ABCDSR*` selection would silently program the wrong mux behavior.

## `sources/bpf-next/drivers/pinctrl/pinctrl-aw9523.c`
- Purpose: full I2C pinctrl + pinmux + pinconf + gpiochip + nested-IRQ driver for the Awinic AW9523 16-pin expander, with reset sequencing and regmap-backed register access.
- Important symbols: `struct aw9523`, `struct aw9523_irq`, `aw9523_pins[]`, `aw9523_pmx[]`, `AW9523_REG_*` helpers, `aw9523_hw_init()`, `aw9523_init_gpiochip()`, `aw9523_init_irq()`, and regmap callbacks that model register holes/volatile/precious state.
- Dependencies/integration: built on Linux `regmap`, `gpio_chip`, `pinctrl`, `pinconf`, `pinmux`, threaded IRQs, optional `vio` regulator, and a mandatory reset GPIO; probe wires all of these together from an `i2c_client`.
- Behavior notes: the driver sets a conservative default state on init and optionally again on remove when power cannot be cut; pinconf maps generic configs onto AW9523 direction/output/drive-mode registers, with Port 0 supporting open-drain and Port 1 effectively fixed to push-pull.
- Risks/study notes: `aw9523_pmx_set_mux()` derives `pin` with `% AW9523_PINS_PER_PORT` before calling `AW9523_REG_PORT_MODE(pin)`, so pins 8-15 appear to update Port 0’s mode register instead of Port 1’s; that is the highest-value path to inspect first. Also note the irq thread returns `ret` values from `regmap_read()` even though the handler type is `irqreturn_t`, so error paths collapse into nonstandard IRQ return codes.

## `sources/bpf-next/drivers/pinctrl/pinctrl-axp209.c`
- Purpose: PMIC-side pinctrl/gpio driver for AXP20x/AXP22x/AXP813 GPIO-capable pins, exposing mux states like GPIO in/out, LDO, and ADC through the parent MFD regmap.
- Important symbols: `struct axp20x_pctrl_desc`, per-variant `axp20x_data`/`axp22x_data`/`axp813_data`, `axp20x_gpio_get_reg()`, `axp20x_pmx_set_mux()`, `axp20x_build_funcs_groups()`, and `axp20x_pctl_probe()`.
- Dependencies/integration: platform driver under an `axp20x` MFD parent; uses parent `struct axp20x_dev->regmap`, Linux pinctrl/gpio frameworks, and DT compatibles `x-powers,axp209-gpio` / `axp221-gpio` / `axp813-gpio`.
- Behavior notes: mux support is data-driven per variant; LDO selection is intentionally not written by pinctrl because the regulator driver owns those bits.
- Risks/study notes: `axp20x_group_pins()` returns `*pins = (unsigned int *)&pctl->desc->pins[selector]`, which relies on `struct pinctrl_pin_desc` layout instead of referencing `.number` explicitly. Also function/group tables are generic while hardware capabilities are variant-specific, so the descriptor masks are the key constraint to verify when tracing behavior.

## `sources/bpf-next/drivers/pinctrl/pinctrl-bm1880.c`
- Purpose: static table-driven SoC pinctrl driver for Bitmain BM1880, with one large pin database plus MMIO pinmux/pinconf logic.
- Important symbols: `bm1880_pins[]`, the massive `enum bm1880_pinmux_functions`, `bm1880_pctrl_groups[]`, `bm1880_pmux_functions[]`, `bm1880_pinconf[]`, `bm1880_pinmux_set_mux()`, and `bm1880_pinconf_cfg_{get,set}()`.
- Dependencies/integration: platform MMIO driver using pinctrl core, generic pinconf parsing, and utility helpers from local `core.h`/`pinctrl-utils.h`; all functional routing is encoded in static C tables rather than DT-specific function maps.
- Behavior notes: groups correspond to named peripheral routes, mux writes operate directly on per-pin 2-bit selectors inside `BM1880_REG_MUX`, and pinconf shares the same register words for pull, Schmitt, slew, and drive-strength control.
- Risks/study notes: `bm1880_pinconf_cfg_get()` reads drive strength with `!!(regval & BIT(bit_offset))`, but `drv_bits` can be multi-bit (`0x03` or `0x02`), so the getter appears to collapse a field into one bit and can misreport strengths. This file is otherwise dominated by static mapping data, so cross-checking tables against datasheet mux values is the main study task.

## `sources/bpf-next/drivers/pinctrl/pinctrl-cy8c95x0.c`
- Purpose: I2C pinctrl/gpio/IRQ driver for Cypress CY8C9520/9540/9560 expanders, including muxed port-register handling, pinconf, PWM-vs-GPIO mode switching, and nested interrupt support.
- Important symbols: `struct cy8c95x0_pinctrl`, `CY8C95X0_*` register map, `CY8C95X0_MUX_REGMAP_TO_OFFSET()`, `cy8c95x0_regmap_{write,update,read}_bits()`, bitmap-based bulk helpers, `cy8c95x0_irq_pending()`, and probe-time sizing of regmap range windows based on 20/40/60 pins.
- Dependencies/integration: uses `regmap` virtual ranges to model registers hidden behind `PORTSEL`, gpiolib bulk ops, pinctrl/pinmux/pinconf, DMI and ACPI quirks for IRQ discovery, optional reset GPIO, and a required `vdd` regulator.
- Behavior notes: the driver compensates for the 4-bit-wide GPORT2 by scattering/gathering bitmaps through `chip->map`; drive-mode registers are write-clear style, so the driver mirrors side effects into the regcache to keep cached state coherent.
- Risks/study notes: `cy8c95x0_irq_setup()` comments that it clears pending IRQ state by reading it, but if `cy8c95x0_irq_pending()` returns true it fails probe with `-EBUSY`; that is worth validating against intended hardware semantics. The regmap indirection and GPORT2 hole are the two core implementation ideas to understand before reading higher-level GPIO paths.

## `sources/bpf-next/drivers/pinctrl/pinctrl-da850-pupd.c`
- Purpose: very small group-only pinconf driver for DA850/OMAP-L138/AM18XX pull-up/pull-down control groups, not a full mux or gpio driver.
- Important symbols: `DA850_PUPD_ENA`, `DA850_PUPD_SEL`, synthetic group names `cp0`..`cp31`, and group config callbacks `da850_pupd_pin_config_group_{get,set}()`.
- Dependencies/integration: platform MMIO driver exposing a pinctrl device whose groups map to control-plane bits rather than concrete per-pin lists; DT uses generic group pinconf mapping.
- Behavior notes: enable register bit clear means bias disabled; enable+select encode pull-up vs pull-down for the corresponding control group.
- Risks/study notes: `get_group_pins()` intentionally returns zero pins, so this is a logical grouping interface only. The exact meaning of each `cpN` group is not documented here, so consumers depend on external binding/datasheet knowledge.

## `sources/bpf-next/drivers/pinctrl/pinctrl-da9062.c`
- Purpose: GPIO-focused subset of a DA9062 PMIC pinctrl driver; it explicitly leaves alternate pinmux support as TODO and mainly wraps GPIO mode, bias, and IRQ translation.
- Important symbols: `struct da9062_pctl`, mode constants `DA9062_PIN_*`, `da9062_pctl_{get,set}_pin_mode()`, GPIO ops, `da9062_gpio_set_config()`, and `da9062_gpio_to_irq()`.
- Dependencies/integration: platform child of the DA9062 MFD core, consuming `da9062->regmap` and `da9062->regmap_irq`; only registers as a gpiochip when the parent firmware node advertises `gpio-controller`.
- Behavior notes: pin mode is cached in `pin_config[]` and reused when switching back to output; input direction also programs active-low/high polarity in hardware based on gpiolib metadata.
- Risks/study notes: there is no pinctrl/pinmux registration yet, so only GPIO clients can use it. Bias rules are mode-sensitive and enforced in software, which means call order matters when debugging `set_config()` failures.

## `sources/bpf-next/drivers/pinctrl/pinctrl-digicolor.c`
- Purpose: Conexant Digicolor pin-mapping driver that exposes per-pin muxing between GPIO and up to three client functions, plus a simple gpiochip implementation.
- Important symbols: `struct dc_pinmap`, `dc_functions[]`, `dc_client_sel()`, `dc_set_mux()`, `dc_pmx_request_gpio()`, and byte-oriented GPIO direction/data helpers built around `GP_CLIENTSEL`, `GP_DRIVE0`, `GP_OUTPUT0`, and `GP_INPUT`.
- Dependencies/integration: platform MMIO driver using pinctrl + gpiolib; pins are generated dynamically as `GP_A0`..`GP_R7`, one group per pin, with pin ranges linking gpiochip numbers back into pinctrl.
- Behavior notes: muxing is encoded as 2-bit selectors in per-collection client-select bytes; GPIO data and direction are handled with per-bank byte registers and a spinlock.
- Risks/study notes: mux writes in `dc_set_mux()` are unlocked while GPIO register writes are locked, so concurrent mux changes could race. The file also explicitly lacks IRQ and pad-config support, so it is only a mux/GPIO transport layer.

## `sources/bpf-next/drivers/pinctrl/pinctrl-eic7700.c`
- Purpose: ESWIN EIC7700 SoC pinctrl/pinmux/pinconf driver with one-pin groups, per-pin function lists embedded in pin descriptors, and probe-time RGMII I/O-voltage programming from a regulator.
- Important symbols: `struct eic7700_pin`, `struct eic7700_pinctrl`, `eic7700_pins[]`, function enum/name table, `EIC7700_PIN_REG()`, field masks like `EIC7700_FUNC_SEL`/`EIC7700_DS`, `eic7700_pinctrl_init_function_groups()`, and `eic7700_set_mux()`.
- Dependencies/integration: platform MMIO driver using generic pinctrl/pinconf APIs plus a `vrgmii` regulator; it does not implement a gpiochip, but it supports gpiolib-backed pinctrl GPIO request/direction callbacks.
- Behavior notes: every pin is its own group; pinconf exposes bias, input enable, Schmitt, and drive strength in microamps, with a special drive-strength range for RGMII and LPDDR refclk pins. Probe also programs `RGMII*_SEL_MODE` to 1.8V or 3.3V.
- Risks/study notes: unspecified function slots default to `F_DISABLED`, so `gpio_disable_free()` can disable essentially any muxable pin even if “disabled” was not explicitly listed in the macro invocation. Also `pin_config_get()` returns `-EINVAL` when the queried setting is false/inactive, which is a useful semantic detail when interpreting pinconf failures.

## `sources/bpf-next/drivers/pinctrl/pinctrl-ep93xx.c`
- Purpose: group-only pinctrl/pinmux driver for EP93xx variants, with separate static pin tables and mux-group definitions for EP9301/9302, EP9307, and EP9312/9315.
- Important symbols: `struct ep93xx_pmx`, `struct ep93xx_pin_group`, `EP93XX_SYSCON_DEVCFG` bit definitions, per-variant `*_pins[]` and `*_pin_groups[]`, `ep93xx_pmx_functions[]`, and `ep93xx_pmx_set_mux()` which updates the shared syscon register through an auxiliary-device helper.
- Dependencies/integration: auxiliary driver layered on a syscon/regmap provider (`ep93xx_regmap_adev`), pinctrl core, and static function/group tables. Muxing is controlled by global `DeviceCfg` bits rather than per-pin registers.
- Behavior notes: group selection maps to fixed bitmask/value combinations; after writing, the driver rereads `DeviceCfg` and reports mismatches as likely hardware limitations.
- Risks/study notes: `ep93xx_pmx_desc` is a mutable static global rewritten in probe based on model, which is risky if multiple instances/variants exist concurrently. Function-group lists are also global and may name groups not present on every variant. There is a visible table typo as well: EP9307’s `"i2s_on_ac97"` group uses `ac97_ep9301_pins` instead of `ac97_ep9307_pins`.

## `sources/bpf-next/drivers/pinctrl/pinctrl-equilibrium.c`
- Purpose: Intel LGM “Equilibrium” pinctrl driver that builds groups/functions dynamically from DT child nodes, manages per-bank pin mux/pad config MMIO, and registers matching gpiochips with optional interrupt-controller support.
- Important symbols: `eqbr_pinctrl_drv_data`, `eqbr_pin_bank`, `eqbr_gpio_ctrl`, `eqbr_irq_*` handlers, `eqbr_set_pin_mux()`, `eqbr_pinconf_{get,set}`, `eqbr_build_groups()`, `eqbr_build_functions()`, `pinbank_probe()`, and `gpiolib_reg()`.
- Dependencies/integration: combines generic pinctrl helpers, generic GPIO chip init, DT-driven group/function descriptions (`pins`, `pinmux`, `groups`, `function` properties), bank discovery via `gpio-ranges`, and MMIO definitions from the local header.
- Behavior notes: pins are auto-named `io-N`; each GPIO bank gets its own generic gpiochip and optional chained IRQ domain; pinconf exposes pull-up/down, open-drain, slew, drive strength, and output-enable by touching pad-control registers or delegating to the paired gpiochip.
- Risks/study notes: `eqbr_irq_type_cfg()` computes `edge_type` but never programs it, so the both-edge path looks incomplete. `pinbank_probe()` scans all DT nodes named `"gpio"` globally rather than only this controller’s children, which can attach unrelated banks. `eqbr_pinconf_set()` handles `PIN_CONFIG_OUTPUT_ENABLE` by forcing output low through `direction_output(..., 0)` and ignores the config argument.

## `sources/bpf-next/drivers/pinctrl/pinctrl-equilibrium.h`
- Purpose: local hardware-definition header for the Equilibrium driver, providing register offsets, helper macros, and the driver-private struct layout shared across the `.c` file.
- Important symbols: pad-control offsets (`REG_PUEN`, `REG_PDEN`, `REG_SRC`, `REG_DCC*`, `REG_OD`, `REG_AVAIL`), GPIO offsets (`GPIO_*`), `PARSE_DRV_CURRENT`, IRQ mode constants, `EQBR_GPIO_MODE`, `funcs_util_ops`, and structs `gpio_irq_type`, `eqbr_pin_bank`, `eqbr_gpio_ctrl`, `eqbr_pinctrl_drv_data`.
- Dependencies/integration: tightly coupled to `pinctrl-equilibrium.c`; the struct layout is effectively the internal ABI for bank discovery, generic gpiochip registration, and DT-built function/group bookkeeping.
- Risks/study notes: the header encodes the assumption that drive current uses 2 bits per pin (`PARSE_DRV_CURRENT`, `DRV_CUR_PINS`), so any future silicon variant with a different field width would need both macro and driver logic updates. It is not a standalone public interface; changes here directly affect runtime register interpretation.
