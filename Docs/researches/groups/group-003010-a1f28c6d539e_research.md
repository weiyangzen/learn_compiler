## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8195.h`
- Purpose: static MT8195 pin database for the MediaTek Paris pinctrl stack; each `MTK_PIN(...)` entry describes one physical pad’s GPIO identity, EINT mapping, drive-strength group, and alternate mux functions.
- Important symbols: `mtk_pins_mt8195[]`, `MTK_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, `DRV_GRP4`, `DRV_FIXED`. Most pins use `DRV_GRP4`; pins `144` onward are mostly fixed/placeholder entries with `MTK_FUNCTION(0, NULL)`.
- Dependencies: relies on `pinctrl-paris.h` for descriptor/macros and on the common Paris driver to consume `struct mtk_pin_desc`.
- Integration role: this header is pure SoC data. A separate MT8195 driver can wire `mtk_pins_mt8195` into `struct mtk_pin_soc` match data consumed by `mtk_paris_pinctrl_probe()`.
- Risks: correctness is entirely table-driven, so any mux label, EINT number, or drive-group typo becomes a runtime pinmux bug. Nonlinear EINT numbering near pins `156` to `164` (`216` to `224`) is an easy maintenance trap. Placeholder/fixed pins with `NULL` function names need special handling elsewhere.
- Study notes: the file shows MT8195 uses the “one pin, many `funcN` choices” Paris model rather than explicit per-group mux tables. Debug-monitor and JTAG functions are mixed directly into the pin list, not separated into debug-only metadata.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8196.h`
- Purpose: MT8196 SoC pin description plus explicit external-interrupt routing metadata. Compared with MT8195, this file carries both mux tables and a dedicated `eint_pins` table.
- Important symbols: `EINT_INVALID_BASE`, `mtk_pins_mt8196[]`, `eint_pins_mt8196[]`, `NO_EINT_SUPPORT`, `MTK_EINT_PIN`. The tail `veint271` to `veint292` entries are virtual EINT-only pins with `NULL` mux names.
- Dependencies: uses `pinctrl-paris.h` macros/types; depends on Paris/common EINT code understanding both `MTK_EINT_FUNCTION(...)` in the pin descriptors and the separate `struct mtk_eint_pin` routing table.
- Integration role: intended for a newer SoC-specific driver that needs explicit `(instance, index, debounce)` EINT routing instead of only the simpler inline `eint_n` field.
- Risks: there are two interrupt representations to keep in sync. Pins with `NO_EINT_SUPPORT` in `mtk_pins_mt8196[]` must also stay aligned with `EINT_INVALID_BASE` entries in `eint_pins_mt8196[]`. The virtual EINT entries are not normal GPIOs, so misuse as regular pins would be a likely bug source.
- Study notes: this SoC has a much larger namespace than earlier MTK parts here, up to pin `292`, and mixes real GPIO banks with virtual interrupt-only entries. Several pins also encode VLP/VCORE domain routing, suggesting more cross-domain mux complexity than the older tables.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8365.h`
- Purpose: legacy MT8365 pin database for the older MediaTek pinctrl framework, not the Paris v2 path.
- Important symbols: `mtk_pins_mt8365[]` of type `struct mtk_desc_pin`; `MTK_PIN(PINCTRL_PIN(...), NULL, "mt8365", ...)` embeds a core `pinctrl_pin_desc` plus SoC-specific mux data. The final pins `147` to `155` are bias-related pads with only GPIO mode exposed here.
- Dependencies: includes `<linux/pinctrl/pinctrl.h>` and `pinctrl-mtk-common.h`, so it belongs to the pre-Paris MediaTek common driver family.
- Integration role: pure descriptor/header input to an MT8365-specific driver elsewhere; the common code will register these pins and expose mux/pinconf support based on the embedded function lists.
- Risks: table-only maintenance risk again dominates. Because this older format bakes the SoC name string (`"mt8365"`) and `PINCTRL_PIN(...)` into each entry, mechanical edits are verbose and easy to get wrong. Function aliases such as swapped MOSI/MISO or reused UART/I2S lines deserve extra review.
- Study notes: compared with Paris tables, this format is denser in macro nesting and carries fewer explicit drive-group annotations. The visible mux list also shows strong overlap between display, audio, storage, JTAG, and connectivity functions on shared pads.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8516.h`
- Purpose: legacy MT8516 pin description table for the older MediaTek common pinctrl implementation.
- Important symbols: `mtk_pins_mt8516[]`, `struct mtk_desc_pin`, `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`. Early entries are named `EINT0`…`EINT25`, then the table shifts into named peripheral pads and high-speed interface pins.
- Dependencies: uses `pinctrl-mtk-common.h` instead of Paris. The data shape matches the older MediaTek pinctrl ABI.
- Integration role: consumed by an MT8516-specific driver to provide muxing/GPIO/EINT metadata to the generic MediaTek pinctrl core.
- Risks: some labels look provisional or easy to mistranscribe, for example `SQICK /* WIP */` on `MSDC1_DAT3`. Many pads expose multiple audio/debug/storage roles, so mux mistakes can create hard-to-debug board bring-up failures. Dedicated high-speed pads near the end have very limited functions and should not be treated like generic GPIOs.
- Study notes: this SoC’s table is smaller than MT8365’s but still mixes standard GPIO naming with semantic pad names (`RTC32K_CK`, `WATCHDOG`, `PWRAP_*`, `MSDC*`). The debug monitor naming convention here uses bracketed suffixes like `DBG_MON_A[6]`.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtmips.c`
- Purpose: generic pinctrl/pinmux implementation for MediaTek/Ralink MIPS SoCs that use simple GPIO mode registers in the system controller rather than per-pin register blocks.
- Important symbols: `struct mtmips_priv`, `mtmips_pctrl_ops`, `mtmips_pmx_group_ops`, `mtmips_pinctrl_index()`, `mtmips_pinctrl_pins()`, `mtmips_pinctrl_init()`, `SYSC_REG_GPIO_MODE`, `SYSC_REG_GPIO_MODE2`.
- Dependencies: kernel pinctrl core APIs, `rt_sysc_r32()/rt_sysc_w32()` from the Ralink arch headers, and SoC-specific tables of `struct mtmips_pmx_group` supplied by per-SoC drivers.
- Integration role: builds pin groups/functions from static SoC tables, synthesizes `ioN` pin names, tracks which pins are currently safe for GPIO, and registers a pinctrl device for `rt2880`/`rt305x`/`rt3883` class drivers.
- Risks: `mtmips_pmx_group_enable()` refuses “double use” only via an error log and still returns success, so callers do not get a hard failure. There is no disable path or conflict resolution once a group is enabled. `mtmips_pmx_func_name()` has no selector bounds check. The file also reuses a static global `mtmips_pctrl_desc`, which is fine for single-instance assumptions but is not strongly instance-isolated.
- Study notes: function `0` is treated specially as GPIO. Group pin lists come from `func[0]`, while non-GPIO mux values come from the selected function entry. This driver assumes contiguous pin ranges per function and derives pin arrays from `pin_first + pin_count`.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtmips.h`
- Purpose: private declarations/macros shared by the MTMIPS generic driver and the SoC-specific Ralink/Mediatek MIPS pinmux tables.
- Important symbols: `FUNC`, `GRP`, `GRP_G`, `struct mtmips_pmx_func`, `struct mtmips_pmx_group`, `mtmips_pinctrl_init()`.
- Dependencies: relies on kernel types/macros such as `ARRAY_SIZE`, `u32`, and `struct platform_device` supplied indirectly by including C files.
- Integration role: this is the table-definition ABI. SoC drivers build static arrays of `mtmips_pmx_func` and `mtmips_pmx_group` with these macros, then pass them into `mtmips_pinctrl_init()`.
- Risks: `value`, `mask`, and `gpio` are `char`, so the design assumes small mux values/masks. That is fine for the visible SoCs but can become a silent limitation for wider fields. The header also does not use `const` on several pointers, so table data becomes writable at runtime.
- Study notes: `GRP()` encodes “GPIO value equals mask,” while `GRP_G()` lets a caller override the GPIO encoding separately. That distinction matters for groups where GPIO is not represented by all-zero/all-one in the mux field.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-paris.c`
- Purpose: common MediaTek “Paris” pinctrl driver implementing pinmux, pinconf, GPIO, DT parsing, debugfs display, and EINT integration for newer MTK SoCs.
- Important symbols/configuration: custom pinconf params `MTK_PIN_CONFIG_TDSEL/RDSEL/PU_ADV/PD_ADV/DRV_ADV`; standard mux function name table `func0`…`func15`; conversion helpers `mtk_drv_adv_to_uA()` / `mtk_drv_uA_to_adv()`; probe path `mtk_paris_pinctrl_probe()`.
- Dependencies: `pinctrl-paris.h`, MTK common v2 types/hooks (`struct mtk_pinctrl`, `struct mtk_pin_desc`, `mtk_hw_get_value`, `mtk_hw_set_value`, `mtk_build_eint`, `mtk_eint_*`), DT binding macros from `dt-bindings/pinctrl/mt65xx.h`, generic pinctrl/gpio core APIs.
- Integration role: SoC-specific code contributes only the pin tables and SoC ops; this file turns them into a working pinctrl+gpio provider, creates one logical pinctrl group per pin, parses `pinmux = <MTK_PIN_NO|FUNC>` DT cells, and bridges pin configuration requests down to SoC callbacks.
- Risks: `mtk_pctrl_build_state()` allocates `ngrps` groups but iterates `npins`, so it implicitly assumes `ngrps == npins`. `mtk_desc` is a mutable static global descriptor that gets rewritten during probe. Advanced drive-strength handling is subtle: group-set will disable advanced mode unless `drive-strength-microamp` or `mediatek,drive-strength-adv` is present. Virtual GPIOs are special-cased for IRQ-only use and can surprise generic GPIO callers.
- Study notes: pin configuration is capability-driven. Many operations early-return `-ENOTSUPP` unless the SoC provided the matching hook (`bias_set_combo`, `adv_drive_get`, `adv_pull_set`, etc.). Debug output from `mtk_pctrl_show_one_pin()` compacts mux, dir, output/input, driving, SMT, IES, and pull state into a single formatted line.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-paris.h`
- Purpose: shared Paris-driver declarations and helper macros for defining SoC pin/function/EINT metadata.
- Important symbols: `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, `MTK_PIN`, `MTK_EINT_PIN`, `PINCTRL_PIN_GROUP`, `mtk_paris_pinctrl_probe()`, `mtk_paris_pinctrl_pm_ops`, `mtk_pctrl_show_one_pin()`.
- Dependencies: common pinctrl headers plus MediaTek-specific `mtk-eint.h` and `pinctrl-mtk-common-v2.h`.
- Integration role: every Paris-style SoC pin header uses these macros to produce arrays of `struct mtk_pin_desc` and, where needed, `struct mtk_eint_pin`.
- Risks: the macros hide compound-literal array creation for `.funcs`, which is convenient but opaque when debugging initializer issues. `MTK_PIN` also trusts callers to provide a valid drive-group token and a properly terminated function list via the macro wrapper.
- Study notes: `PINCTRL_PIN_GROUP` packages a pingroup and function-data pair, but the common Paris driver shown here mostly operates in a one-pin-per-group model; this macro is likely for SoC descriptions in adjacent code not shown.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt2880.c`
- Purpose: RT2880-specific pinmux driver that declares the available mux groups and binds them to the generic MTMIPS pinctrl core.
- Important symbols/configuration: GPIO mode bits such as `RT2880_GPIO_MODE_I2C`, `..._SPI`, `..._PCI`; function arrays like `i2c_grp[]`; group table `rt2880_pinmux_data_act[]`; probe `rt2880_pinctrl_probe()`.
- Dependencies: `pinctrl-mtmips.h`, OF platform driver registration, and the MTMIPS core implementation in `pinctrl-mtmips.c`.
- Integration role: supplies the SoC-specific mux topology only. The generic MTMIPS core handles all pinctrl registration and register writes.
- Risks: entirely table-driven, so wrong `pin_first/pin_count` or wrong mode bit directly misprograms hardware. All groups here use a single-bit mux field, so any later SoC revision needing multi-bit selection would require structural changes, not just table edits.
- Study notes: the final `{ 0 }` sentinel is what the core uses to count groups. Compatibility strings include both `"ralink,rt2880-pinctrl"` and `"ralink,rt2880-pinmux"`.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt305x.c`
- Purpose: shared pinmux driver for RT305x-family parts (`rt305x`, `rt3350`, `rt3352`, `rt5350`) using the generic MTMIPS backend.
- Important symbols/configuration: multi-bit UARTF mode field (`RT305X_GPIO_MODE_UART0_MASK/SHIFT` and variants like `PCM_UARTF`, `GPIO_I2S`); SoC-specific group tables `rt3050_pinmux_data[]`, `rt3352_pinmux_data[]`, `rt5350_pinmux_data[]`; runtime SoC dispatch in `rt305x_pinctrl_probe()`.
- Dependencies: arch-specific SoC detection helpers `soc_is_rt5350()`, `soc_is_rt305x()`, `soc_is_rt3350()`, `soc_is_rt3352()`, plus the MTMIPS generic driver.
- Integration role: maps different SoC revisions onto different mux group tables while reusing the same platform driver.
- Risks: probe chooses tables by runtime SoC ID, not by compatible alone, so arch detection must stay consistent with DT. The `"uartf"` group is especially subtle because different mode values expose different subsets/pin ranges. The match table includes `"ralink,rt2880-pinmux"`, which looks broad enough to deserve scrutiny.
- Study notes: `GRP(..., mask, shift)` is used for true bitfields here, not just single-bit gates. `spi_cs1` groups demonstrate per-group alternative function values inside the same mux field.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt3883.c`
- Purpose: RT3883-specific mux driver on top of the MTMIPS generic core, covering more complex PCI and Ethernet muxing than RT2880/RT305x.
- Important symbols/configuration: UARTF field macros, PCI field macros (`RT3883_GPIO_MODE_PCI_MASK/SHIFT`), LNA A/G fields, group tables for `pci`, `ge1`, `ge2`, `lna a`, `lna g`.
- Dependencies: `pinctrl-mtmips.h`, OF platform APIs, MTMIPS core.
- Integration role: contributes SoC data so the generic MTMIPS layer can program the RT3883 system-controller mux registers.
- Risks: PCI exposes four function values over one field (`pci-dev`, `pci-host2`, `pci-host1`, `pci-fnc`), so mistakes here can fundamentally alter board role. As with RT305x, the OF match table includes `"ralink,rt2880-pinmux"`, which is worth validating against intended binding behavior.
- Study notes: compared with the other Ralink tables, this one shows the main value of the generic core: different SoCs vary only in declarative mux tables, while the register programming model stays the same.

## `sources/bpf-next/drivers/pinctrl/meson/Kconfig`
- Purpose: build-time configuration menu for Amlogic/Meson pinctrl drivers.
- Important symbols/configuration: top-level `PINCTRL_MESON` menuconfig selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, `REGMAP_MMIO`; SoC options include legacy `MESON8*`, `GX*`, `AXG`, `G12A`, `A1`, `S4`, `AMLOGIC_A4`, `AMLOGIC_C3`, `AMLOGIC_T7`.
- Dependencies: mostly `ARM64 || COMPILE_TEST` for newer parts, `ARM || COMPILE_TEST` for Meson8-era parts, and `OF`.
- Integration role: controls which object files from the Meson makefile are compiled and whether helper PMX layers (`PINCTRL_MESON8_PMX`, `PINCTRL_MESON_AXG_PMX`) are pulled in.
- Risks: `PINCTRL_AMLOGIC_A4` is `bool`, unlike most other SoC drivers here which are `tristate`, so it cannot be modularized independently. Help text claims new SoCs need only DTS additions, but the visible makefile still builds a dedicated `pinctrl-amlogic-a4.o`.
- Study notes: the hidden helper configs (`*_PMX`) are implementation detail toggles selected by front-facing SoC options; they are not meant for direct user selection.

## `sources/bpf-next/drivers/pinctrl/meson/Makefile`
- Purpose: maps Kconfig symbols to the Meson/Amlogic pinctrl object files.
- Important symbols/configuration: common objects `pinctrl-meson.o`, `pinctrl-meson8-pmx.o`, `pinctrl-meson-axg-pmx.o`; per-SoC objects including `pinctrl-amlogic-a4.o`, `...-c3.o`, `...-t7.o`.
- Dependencies: tightly coupled to the Kconfig symbol names in the adjacent file.
- Integration role: expresses the layering where multiple SoC frontends share PMX helper objects, while the A4/C3/T7 path is built as standalone objects under the Meson directory.
- Risks: build wiring errors here silently remove driver coverage even if code exists. The `PINCTRL_AMLOGIC_A4` entry follows the `bool` Kconfig choice, so it will only ever build in, not as a module.
- Study notes: there is no helper object for `pinctrl-amlogic-a4.c`; it stands alone, unlike the older Meson families that split core PMX logic from SoC data files.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-a4.c`
- Purpose: DT-driven Amlogic pinctrl/GPIO driver for newer SoCs (`a4`, `s7`, `s6`) that discovers banks, groups, functions, and per-pin mux values from the device tree rather than hardcoding large C tables.
- Important symbols/configuration: `struct aml_pinctrl`, `struct aml_gpio_bank`, `struct aml_pctl_group`, `struct aml_pmx_func`; register classes `AML_REG_PULLEN/PULL/DIR/OUT/IN/DS`; private multi-bank mux quirks via `struct multi_mux`, `s7_priv_data`, `s6_priv_data`.
- Dependencies: regmap/MMIO, generic pinctrl/gpio core, DT parsing helpers (`pinconf_generic_parse_dt_pinmux`, `pinconf_generic_parse_dt_config`), `dt-bindings/pinctrl/amlogic,pinctrl.h` for bank IDs.
- Integration role: parses child DT nodes into two categories: GPIO banks (`gpio-controller`) and function nodes (children with `pinmux` data). It then registers one pinctrl device plus one gpiochip per bank, with per-pin muxing and limited generic pinconf support.
- Risks: several paths drop or ignore errors. `aml_pmx_set_mux()` does not propagate per-pin `aml_pctl_set_function()` failures. `aml_pinconf_group_set()` ignores the return from `aml_pinconf_set()`. `aml_gpio_get()` ignores `regmap_read()` failure. The whole design is very DT-structure-sensitive: missing `reg-names`, malformed `gpio-ranges`, or unexpected parent/child naming breaks runtime parsing. Sparse global pin numbering (`bank_id << 8 | offset`) is also unusual and worth remembering while debugging.
- Study notes: drive strength is normalized to only four buckets (`500`, `2500`, `3000`, `4000` uA). Multi-bank mux quirks let a “subordinate” bank’s pins program bits in another bank’s mux register, which is the main reason for the `multi_mux` machinery. This driver is much more generic than the MTK or older Meson table-based drivers because DT supplies both group membership and mux values.
