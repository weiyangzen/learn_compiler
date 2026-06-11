## `sources/bpf-next/drivers/pinctrl/pinctrl-ocelot.c`
- Purpose: unified pinctrl/gpio/IRQ driver for multiple Microsemi/Microchip switch SoCs. Most of the file is SoC-specific pin capability tables plus a shared register-level implementation.
- Important symbols: `struct ocelot_pinctrl`, `struct ocelot_pin_caps`, `struct ocelot_match_data`; mux helpers `ocelot_pinmux_set_mux()` and `lan966x_pinmux_set_mux()`; pinconf helpers `ocelot_hw_get_value()/set_value()`; GPIO/IRQ paths `ocelot_gpiochip_register()` and `ocelot_irq_handler()`.
- Configuration model: older families use 2-bit muxing via `ALT0/ALT1`; LAN966x/LAN969x/LAN9645x use up to 3 bits and can expose `a_functions[]` as extra mux slots. `stride` handles 32-pin register blocks; `altm_stride` depends on pin count or `n_alt_modes`.
- Dependencies/integration: built on Linux pinctrl, pinconf, gpiolib, irqchip, regmap, reset APIs; `of_match` selects per-SoC descriptors and optional extended pinconf MMIO resource 1. Compatible strings include `mscc,*-pinctrl` and `microchip,*-pinctrl`.
- Risks: mux register updates are explicitly racy because ALT bits are split across multiple registers; LAN9645x `gpio_request_enable()` is a no-op unlike other variants; pinconf support is partial and depends on `confops` plus presence of a second MMIO resource; the file’s correctness is table-driven, so datasheet mismatches would silently misroute functions.
- Study notes: focus on how `ocelot_pin_function_idx()` bridges function enums to per-pin tables, how `ocelot_create_group_func_map()` synthesizes pinctrl group membership from those tables, and how level IRQ re-triggering is handled with a workqueue in `ocelot_irq_unmask_level()`.

## `sources/bpf-next/drivers/pinctrl/pinctrl-palmas.c`
- Purpose: TI Palmas/TPS65913/TPS80036 PMIC pinctrl driver, centered on mux-option selection and per-pin pull/open-drain configuration rather than GPIO service.
- Important symbols: `struct palmas_pingroup` encodes one-pin groups, mux register location, and up to four selectable `opt[]`; `struct palmas_pin_info` ties a mux option to optional pull-up/down and open-drain metadata; `palmas_pinctrl_set_mux()` and `palmas_pinconf_get()/set()` are the core operations.
- Configuration model: functions are exposed both as abstract named functions (`gpio`, `led`, `usb_psel`, etc.) and direct mux options (`opt0`..`opt3`). Probe reads the hardware mux state into `pins_current_opt[]`, which pinconf later uses to decide which option-specific registers are valid.
- Dependencies/integration: depends on the parent `struct palmas` MFD device and its register helpers `palmas_read()`/`palmas_update_bits()`. DT compatibles select either `tps65913_pingroups` or `tps80036_pingroups`; DT booleans `ti,palmas-enable-dvfs1/2` toggle PAD3 DVFS bits during probe.
- Risks: pinconf behavior is heavily conditional on the currently selected mux option, so a pin may support pull/open-drain in one mode and reject it in another; `palmas_pinctrl_desc` is a shared static descriptor whose `.name` is overwritten at probe; unsupported combinations fail at runtime rather than being prevalidated.
- Study notes: read the macro-generated metadata top-down: group name arrays -> `palmas_pin_function[]` -> `pin_*_info` capability objects -> `tps65913_pingroups`/`tps80036_pingroups`. That chain explains almost all behavior.

## `sources/bpf-next/drivers/pinctrl/pinctrl-pef2256.c`
- Purpose: compact pinmux driver for the PEF2256/FALC56 framer, exposing eight pins (`RP[A-D]`, `XP[A-D]`) whose function is selected through four port-configuration registers.
- Important symbols: versioned register field definitions (`PEF2256_12_*`, `PEF2256_2X_*`), `struct pef2256_pinreg_desc`, `struct pef2256_function_desc`, `pef2256_set_mux()`, and `pef2256_reset_pinmux()`.
- Configuration model: version 1.2 and version 2.x use different bit layouts and function sets. v2.x adds GPIO-like functions (`GPI`, `GPOH`, `GPOL`) and `LOS`; both versions share the same 1-group-per-pin pinctrl model.
- Dependencies/integration: integrates as a child of the framer device using `pef2256_get_regmap()` and `pef2256_get_version()` from `<linux/framer/pef2256.h>`. Probe also copies the parent firmware node onto the platform device with `device_set_node()`.
- Risks: probe unconditionally rewrites all PC1..PC4 registers in `pef2256_reset_pinmux()`, so any preexisting hardware pinmux state is discarded; there is no pinconf/gpio layer, only mux selection.
- Study notes: the notable design choice is the forced reset away from hardware defaults because the reset mux maps every receive/transmit pin to shared `SYPR/SYPX` signals, which the driver treats as unusable.

## `sources/bpf-next/drivers/pinctrl/pinctrl-pic32.c`
- Purpose: PIC32 pinctrl plus a separate GPIO/IRQ driver for PIC32MZ DA-class PPS-capable pins. The file is dominated by exhaustive PPS input/output routing tables.
- Important symbols: `struct pic32_pin_group` with per-pin `struct pic32_desc_function[]` mux mappings; `pic32_pinmux_enable()` writes PPS registers; custom pinconf params `PIN_CONFIG_MICROCHIP_DIGITAL` / `PIN_CONFIG_MICROCHIP_ANALOG`; separate probes `pic32_pinctrl_probe()` and `pic32_gpio_probe()`.
- Configuration model: `pic32_functions[]` describes logical PPS functions and admissible pin groups, while `pic32_groups[]` maps each concrete pin to the register/value needed for each function. GPIO banks are fixed 16-pin slices backed by the register constants in `pinctrl-pic32.h`.
- Dependencies/integration: relies on platform MMIO, clocks, generic pinctrl/gpiolib/irqchip, DT compatibles `microchip,pic32mzda-pinctrl` and `microchip,pic32mzda-gpio`, plus a required `microchip,gpio-bank` property for GPIO children. Both drivers register via `arch_initcall()`.
- Risks: several paths look fragile in the visible code. `pic32_gpio_set_direction()` passes a global pin number into bank-local GPIO direction helpers; `pic32_gpio_irq_set_type()` writes `irqd_to_hwirq(data)` directly instead of `BIT(hwirq)`; `pic32_gpio_get_pending()` uses `(mask && cnne_fall)` instead of bitwise `&`; `PIN_CONFIG_LEVEL` get/set semantics appear inconsistent because `get` returns direction, not output level.
- Study notes: this driver is best understood as two layers: PPS mux programming through system-wide registers, and per-bank GPIO/pinconf/IRQ control through bank-local registers. The macro-expanded tables are the real source of truth.

## `sources/bpf-next/drivers/pinctrl/pinctrl-pic32.h`
- Purpose: register map header for the PIC32 pinctrl/gpio driver, defining offsets for per-port GPIO registers and PPS input/output selection registers.
- Important symbols: port register offsets (`ANSEL_REG`, `TRIS_REG`, `PORT_REG`, `ODCU_REG`, `CN*`), PPS input selectors (`INT1R`..`REFCLKI4R`), and PPS output selectors (`RPA14R`..`RPG9R`).
- Dependencies/integration: consumed directly by `pinctrl-pic32.c`; these constants are ABI-relevant because the C file writes them as raw MMIO offsets.
- Risks: the header is pure numeric mapping, so any SoC-variant mismatch would misprogram hardware without type-level protection. There is no namespacing beyond macros, and no compile-time validation against the pin tables.
- Study notes: use this file alongside `pic32_groups[]`: each `muxreg` field in the group table is one of these offsets, and the GPIO helpers use the port-register block constants.

## `sources/bpf-next/drivers/pinctrl/pinctrl-pistachio.c`
- Purpose: combined pinctrl/gpio/IRQ driver for the Pistachio SoC, covering MFIO pins, a few dedicated JTAG/reset pins, mux selection, pad configuration, GPIO banks, and chained GPIO interrupts.
- Important symbols: `struct pistachio_function` and `struct pistachio_pin_group`; mux handler `pistachio_pinmux_enable()`; pinconf handlers for Schmitt, pull state, slew, and drive strength; GPIO helpers `gpio_mask_writel()` and bank registration in `pistachio_gpio_register()`.
- Configuration model: most pins are one-pin groups. Simple pins have one fixed function; muxable pins carry up to three `mux_option[]` entries plus register/shift/mask metadata. Some functions also require a scenario selector in `PADS_SCENARIO_SELECT`, captured by `FUNCTION_SCENARIO(...)`.
- Dependencies/integration: uses generic pinctrl/gpiolib/irqchip with DT compatible `img,pistachio-system-pinctrl`. GPIO banks are discovered through child firmware nodes named `gpio0`..`gpio5`, each of which must expose `gpio-controller` and an IRQ.
- Risks: scenario handling in `pistachio_pinmux_enable()` compares `pf->scenarios[]` against the group selector index, which works only because group ordering currently mirrors MFIO pin numbering; GPIO registration is manual (`gpiochip_add_data()`/`gpiochip_remove()`), so partial-failure cleanup matters; pin muxing silently disables GPIO mode when a pin range exists.
- Study notes: the file’s structure is cleanly split into pad config registers, mux/scenario tables, then GPIO bank logic. For understanding behavior, start with `pistachio_groups[]` and `pistachio_functions[]`, then trace how `pistachio_pinmux_enable()` translates those tables into register writes.
