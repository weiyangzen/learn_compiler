## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1625.c`
- Purpose: SoC-specific pinctrl description for Realtek RTD1625, split into four pin domains (`iso`, `isom`, `ve4`, `main2`) and registered as one `platform_driver`.
- Important symbols: per-domain pin enums and `pinctrl_pin_desc` tables, `rtd1625_*_pin_groups`, `rtd1625_*_pin_functions`, mux tables (`rtd1625_*_muxes`), pin config tables (`*_configs`, `*_sconfigs`), register coverage (`*_reg_ranges`), and four `rtd_pinctrl_desc` instances selected by OF compatible string.
- Dependencies: Linux pinctrl/platform/of APIs plus Realtek-local abstractions from `pinctrl-rtd.h` such as `RTK_PIN_MUX`, `RTK_PIN_CONFIG*`, `RTK_PIN_SCONFIG`, `rtd_pinctrl_probe`, and `realtek_pinctrl_pm_ops`.
- Integration role: pure data-driven hardware description; `rtd1625_pinctrl_probe()` just fetches the matched descriptor and hands it to the shared Realtek probe path. Device tree compatibility decides which register bank/domain is instantiated.
- Risks: this file is almost entirely cross-referenced string/table data, so consistency bugs are easy. Visible examples worth checking are `"spdif_sel"` in `rtd1625_iso_spdif_in_coaxial_groups` with no matching pin/group shown here, and `aupu0/aupu1_*` names in `main2` where nearby naming uses `aucpu*`; either can break function/group lookup if the shared framework expects exact string matches.
- Study notes: selector pins like `hi_width`, `sf_en`, `*_loc`, and voltage-select pins are modeled as pseudo-pins with mux entries, not normal GPIOs. `configs` and `sconfigs` show which pads support richer electrical settings versus simple mux-only control.

## `sources/bpf-next/drivers/pinctrl/renesas/Kconfig`
- Purpose: Kconfig menu for all Renesas pinctrl drivers, covering legacy SH/R-Mobile/R-Car PFC drivers and newer RZ-family pinctrl/GPIO drivers.
- Important symbols: umbrella `PINCTRL_RENESAS`; layering helpers `PINCTRL_SH_PFC`, `PINCTRL_SH_PFC_GPIO`, `PINCTRL_SH_FUNC_GPIO`; many SoC options (`PINCTRL_PFC_*`, `PINCTRL_RZA1`, `PINCTRL_RZG2L`, `PINCTRL_RZT2H`, `PINCTRL_RZV2M`, etc.).
- Dependencies/configuration: `PINCTRL_RENESAS` defaults on for `ARCH_RENESAS || SUPERH` and auto-selects SoC drivers from architecture symbols. Newer drivers usually depend on `OF` and generic pinctrl helpers; `PINCTRL_RZT2H` additionally depends on `64BIT`.
- Integration role: build-time switchboard. It controls which SoC description files and common backends are compiled, and encodes which drivers are core pinctrl-only versus pinctrl+GPIO.
- Risks: config-to-object mapping is not always 1:1; several SoC configs reuse another SoC’s implementation file, so Kconfig additions must stay aligned with `Makefile`, `core.c` OF matches, and the actual shared pinmux data.
- Study notes: `PINCTRL_SH_FUNC_GPIO` explicitly keeps legacy “function GPIO” support alive for old SH platforms, separate from normal GPIO-port handling.

## `sources/bpf-next/drivers/pinctrl/renesas/Makefile`
- Purpose: object build map for the Renesas pinctrl subtree.
- Important symbols: common SH PFC backend objects (`core.o`, `pinctrl.o`, `gpio.o`), SoC-specific PFC tables (`pfc-*.o`), and newer standalone drivers (`pinctrl-rza1.o`, `pinctrl-rzg2l.o`, `pinctrl-rzt2h.o`, etc.).
- Dependencies/configuration: driven entirely by `CONFIG_PINCTRL_*` symbols from `Kconfig`. `CONFIG_COMPILE_TEST=y` injects SH CPU include paths for older SoC table files that need architecture-private headers.
- Integration role: expresses code sharing. Examples: `CONFIG_PINCTRL_PFC_R8A7742` builds `pfc-r8a7790.o`, `R8A7743/R8A7744` reuse `pfc-r8a7791.o`, `R8A774A1` reuses `pfc-r8a7796.o`.
- Risks: reuse mappings are easy to miss during maintenance; a new Kconfig symbol can compile successfully yet still fail runtime matching if the corresponding object or OF data was not wired in elsewhere.
- Study notes: this file is the quickest way to see which Renesas SoCs are table aliases versus having dedicated source files.

## `sources/bpf-next/drivers/pinctrl/renesas/core.c`
- Purpose: shared SuperH/Renesas PFC runtime for resource mapping, register I/O, mux programming, suspend/resume state save, driver probing, and optional debug-time table validation.
- Important symbols: `sh_pfc_map_resources()`, `sh_pfc_phys_to_virt()`, `sh_pfc_read()/write()`, `sh_pfc_config_mux()`, `sh_pfc_init_ranges()`, `sh_pfc_suspend_init()`, `sh_pfc_probe()`, `sh_pfc_of_table`, `sh_pfc_id_table`, and the large `DEBUG` checker (`sh_pfc_check_info()` and helpers).
- Dependencies: platform resources, device tree match data, PSCI for suspend handling, pinctrl core registration via `sh_pfc_register_pinctrl()`, optional GPIO backend via `sh_pfc_register_gpiochip()`, and SoC tables from `sh_pfc_soc_info`.
- Integration role: the central interpreter for the SoC description files. It converts mark enums into configuration-register writes by walking `pinmux_data`, finding the target enum in `cfg_regs`, and programming the field. Probe order is pinctrl first, GPIO second.
- Risks: several hard-fail assumptions. `sh_pfc_phys_to_virt()` and raw-reg helpers `BUG()` on bad tables or unsupported widths; `gpio`-facing callers depend on SoC metadata being exact. `sh_pfc_map_resources()` also collapses any ioremap error into `-ENOMEM`, losing the original cause. IRQ values from `platform_get_irq()` are stored without per-entry validation.
- Study notes: `sh_pfc_init_ranges()` supports two table styles: modern sparse pin numbers, or legacy “pin == -1” continuous numbering. The `DEBUG` section is valuable for understanding expected SoC-table invariants: unique names/enums, non-orphan groups, drive/bias consistency, and register bit overlap checks.

## `sources/bpf-next/drivers/pinctrl/renesas/core.h`
- Purpose: small internal header exposing shared SH PFC APIs between the core, pinctrl, and GPIO pieces.
- Important symbols: `struct sh_pfc_pin_range`, `sh_pfc_register_gpiochip()`, `sh_pfc_register_pinctrl()`, raw/typed register accessors, `sh_pfc_get_pin_index()`, and `sh_pfc_config_mux()`.
- Dependencies: includes `sh_pfc.h` for the main data structures and SoC-table definitions.
- Integration role: the narrow contract between the common runtime and helper modules; most logic lives in `core.c`, while this header keeps only the pieces other files need.
- Risks: minimal by itself, but its API reflects core assumptions such as pin-range translation and shared direct register access.
- Study notes: if tracing call flow, `gpio.c` uses `sh_pfc_get_pin_index()` and raw-reg helpers; pinctrl-side code not shown here will use the same surface.

## `sources/bpf-next/drivers/pinctrl/renesas/gpio.c`
- Purpose: GPIO frontend layered on top of SH PFC metadata and data registers, with optional legacy “function GPIO” support.
- Important symbols: `struct sh_pfc_chip`, `struct sh_pfc_gpio_data_reg`, `gpio_setup_data_regs()`, `gpio_pin_request/free`, direction/get/set helpers, `gpio_function_request()`, `sh_pfc_add_gpiochip()`, and `sh_pfc_register_gpiochip()`.
- Dependencies: Linux `gpio_chip`, pinctrl consumer helpers (`pinctrl_gpio_request`, `pinctrl_gpio_direction_*`), SoC `data_regs`, pin enum metadata, and shared helpers from `core.h`.
- Integration role: maps GPIO offsets to PFC data-register bits using pin enum IDs, caches register shadows for output writes, and exposes either real GPIO ports or deprecated function-selection pseudo-GPIOs depending on config.
- Risks: table correctness is critical. `gpio_setup_data_reg()` `BUG()`s if a pin enum cannot be found in `data_regs`. The code assumes all GPIO data registers live in one memory window chosen from the first data register. Shadow register updates are not visibly locked, so concurrent writers depend on higher-level serialization assumptions.
- Study notes: `gpio_pin_to_irq()` walks SoC-provided `gpio_irq` tables instead of deriving IRQs arithmetically. Function GPIOs are deliberately discouraged: requests emit a one-time deprecation notice and directly call `sh_pfc_config_mux()` with `PINMUX_TYPE_FUNCTION`.

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-emev2.c`
- Purpose: Emma Mobile EV2 SoC pinmux table file defining pins, marks, groups, functions, and configuration-register layouts for the shared SH PFC core.
- Important symbols: macro generators (`CPU_ALL_PORT`, `CPU_ALL_NOGP`, `EMEV_MUX_PIN`), the big enum ranges (`PINMUX_DATA_BEGIN/END`, `PINMUX_FUNCTION_BEGIN/END`, `PINMUX_MARK_BEGIN/END`), `pinmux_pins`, `pinmux_data`, `pinmux_groups`, `pinmux_functions`, `pinmux_config_regs`, and exported `emev2_pinmux_info`.
- Dependencies: purely table-driven and built on `sh_pfc.h` macros like `PINMUX_DATA`, `PINMUX_IPSR_NOFN`, `SH_PFC_PIN_GROUP`, `BUS_DATA_PIN_GROUP`, and `PINMUX_CFG_REG`.
- Integration role: feeds `core.c` everything needed to translate logical functions into writes to `GPSR*` and `CHG_PINSEL_*` registers. This file is selected by `CONFIG_PINCTRL_PFC_EMEV2` and matched by `renesas,pfc-emev2`.
- Risks: maintenance complexity is high because the same hardware fact is repeated across enums, `pinmux_data`, groups, function lists, and config-register tables. A mismatch in any one layer can silently break muxing or trigger debug-table validation failures.
- Study notes: the visible file focuses on mux selection, not richer pinconf. The comment on `pinmux_pins` explicitly says no config flags are recorded because this driver does not handle pinconf here. It also models pins without GPIO ports separately (`PIN_NOGP`), which matters for range construction in the common core.
