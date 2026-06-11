## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra210.c`
- Purpose: SoC data table for the Tegra210 pinctrl driver. It does not implement pinctrl logic itself; it enumerates pins, pin groups, mux functions, drive groups, register offsets/bitfields, and binds them to the generic Tegra pinctrl core via `tegra_pinctrl_probe()`.
- Important symbols: `_GPIO`, `_PIN`, `NUM_GPIOS`, `tegra210_pins[]`, many `*_pins[]` one-pin groups, `enum tegra_mux`, `tegra210_functions[]`, `PINGROUP(...)`, `DRV_PINGROUP(...)`, `tegra210_groups[]`, `tegra210_pinctrl`.
- Configuration model: GPIO-capable pins are numbered first to match the GPIO driver (`gpio_compatible = "nvidia,tegra210-gpio"`), then non-GPIO pins are appended. `PINGROUP` entries describe mux register offset, pull-up/down, tristate, input, open-drain, high-voltage receiver, Schmitt, drive type, LPDR, and optional drive-strength register layout. `DRV_PINGROUP` creates pure drive-strength-only groups for shared electrical tuning.
- Dependencies: Linux pinctrl/platform/of headers plus Tegra shared core in `pinctrl-tegra.h`; runtime integration depends on `tegra_pinctrl_probe()` and `tegra_pinctrl_pm`.
- Integration role: Supplies the compatible string `"nvidia,tegra210-pinmux"` and a `platform_driver` registered at `arch_initcall`, so DT probing selects this SoC description and the common Tegra backend exposes groups/functions to the pinctrl framework.
- Risks: The file is heavily macro/data driven; any wrong register offset, bank, bit position, or mismatched `*_pins[]` array silently misprograms hardware. Empty drive groups such as `drive_sdmmc2_pins[]`/`drive_sdmmc4_pins[]` indicate placeholders that still get `DRV_PINGROUP` entries, so consumers must rely on hardware/DT correctness rather than compile-time validation.
- Study notes: Tegra210 adds more mux metadata than older Tegra parts (`hsm_in_mux`, `schmitt_in_mux`, `drvtype_in_mux` all true). Good reading path is `tegra210_pinctrl` -> `tegra210_groups[]` -> `PINGROUP` macro expansion to understand how DT group names map to concrete register programming.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra234.c`
- Purpose: Tegra234 pinctrl description for both the main pinmux block and the always-on (`aon`) pinmux block. Like other Tegra files, it is declarative SoC data consumed by the shared Tegra pinctrl core.
- Important symbols: two pin enums split between main and AON ranges, `tegra234_pins[]`, `tegra234_aon_pins[]`, per-pin `*_pins[]` arrays, `enum tegra_mux_dt`, `tegra234_functions[]`, layered macros `PIN_PINGROUP_ENTRY_*`, `DRV_PINGROUP_ENTRY_*`, `PINGROUP(...)`, `tegra234_groups[]`, `tegra234_aon_groups[]`, `tegra234_pinctrl`, `tegra234_pinctrl_aon`.
- Configuration model: Compared with Tegra210/30, this file exposes richer mux metadata: `sfsel_bit`, `e_io_hv_bit`, `pbias_buf_bit`, `preemp_bit`, `rfu_in_bit` placeholders, plus optional per-group drive configuration embedded by `drive_<group>` macro fragments. Some groups have no drive register entry via `DRV_PINGROUP_ENTRY_N`.
- Dependencies: Linux `property.h`, `module.h`, `mod_devicetable.h`, platform/pinctrl headers, and Tegra shared pinctrl core. Probe uses `device_get_match_data()` to select either main or AON `tegra_pinctrl_soc_data`.
- Integration role: One `platform_driver` matches both `"nvidia,tegra234-pinmux"` and `"nvidia,tegra234-pinmux-aon"`. The SoC data objects define different pin/group tables but share the same function-name table and common backend.
- Risks: This file mixes several register regions with large sparse offsets (`0x0000`, `0x15000`, `0x19000`, etc.), so bank/offset mistakes are easy. Main and AON pin enums live in separate anonymous enums, so maintenance requires care to avoid assuming one contiguous namespace. Many capabilities are encoded by numeric literal bits in macros, which makes review harder and errors subtle.
- Study notes: The biggest architectural difference from older Tegra files is the dual-domain support and macro composition for “pin entry” versus “drive entry”. Also note `sfsel_in_mux = true`, indicating GPIO/SFIO select is treated as part of mux handling in the backend.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra30.c`
- Purpose: Tegra30 pinctrl SoC table. It defines the older Tegra30 pin namespace, mux options, and shared drive groups for the common Tegra backend.
- Important symbols: `_GPIO`, `_PIN`, `NUM_GPIOS`, `tegra30_pins[]`, large set of single-pin `*_pins[]`, grouped electrical domains like `drive_ao1_pins[]`, `drive_lcd2_pins[]`, `enum tegra_mux`, `tegra30_functions[]`, `PINGROUP(...)`, `DRV_PINGROUP(...)`, `tegra30_groups[]`, `tegra30_pinctrl`.
- Configuration model: Each `PINGROUP` encodes four mux choices plus standard pinconf bits: mux, pull-up/down, tristate, input-enable, optional open-drain, and optional IO reset. Electrical tuning is not per-pin; `DRV_PINGROUP` entries describe shared drive domains spanning multiple pins, with HSM/Schmitt/low-power mode and drive/slew controls.
- Dependencies: Linux platform/of/pinctrl headers plus Tegra shared core. `gpio_compatible = "nvidia,tegra30-gpio"` ties numbering to the GPIO driver.
- Integration role: Provides the `"nvidia,tegra30-pinmux"` match entry and registers the platform driver at boot via `arch_initcall`. The common Tegra backend interprets these tables to expose functions/groups to DT pinctrl consumers.
- Risks: Shared drive groups couple unrelated pins electrically, so a bad domain definition affects several pads at once. Several mux options include `INVALID`, `RSVD*`, or overloaded peripheral alternatives (`SPI2`/`SPI2_ALT`, multiple `VI_ALT*`), which means DT mistakes can still pick syntactically valid but semantically wrong configurations.
- Study notes: Compared with Tegra210, Tegra30 has a simpler feature model: `hsm_in_mux`, `schmitt_in_mux`, and `drvtype_in_mux` are all false, and drive settings are more explicitly domain-based. The file is a good example of how older Tegra pinmux generations were organized around broad pad groups.

## `sources/bpf-next/drivers/pinctrl/ti/Kconfig`
- Purpose: Adds the build-time option for TI’s IODelay pin configuration driver.
- Important symbols/configuration: `config PINCTRL_TI_IODELAY`, `tristate`, dependency on `OF` and `SOC_DRA7XX || COMPILE_TEST`, and selects `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, `REGMAP_MMIO`.
- Dependencies: Device tree support is mandatory; the implementation is targeted at DRA7-class SoCs but can be compile-tested elsewhere.
- Integration role: Gates compilation of `pinctrl-ti-iodelay.o` and ensures the generic pinctrl helper infrastructure and regmap MMIO support are present.
- Risks: The Kconfig entry only advertises DRA7 usage; if the source later grows more SoC variants, this help/dependency text must stay aligned.
- Study notes: The `GENERIC_PINMUX_FUNCTIONS` select is notable because the implementation is pinconf-focused and does not define pinmux ops; it still relies on generic pinctrl group infrastructure.

## `sources/bpf-next/drivers/pinctrl/ti/Makefile`
- Purpose: Builds the TI IODelay driver when enabled.
- Important symbols/configuration: `obj-$(CONFIG_PINCTRL_TI_IODELAY) += pinctrl-ti-iodelay.o`.
- Dependencies: Directly tied to the `PINCTRL_TI_IODELAY` Kconfig symbol.
- Integration role: Minimal glue from Kbuild to the single source file.
- Risks: None visible beyond ordinary Kconfig/Makefile symbol drift.
- Study notes: This subdirectory currently exposes exactly one TI pinctrl-related object in the provided subset.

## `sources/bpf-next/drivers/pinctrl/ti/pinctrl-ti-iodelay.c`
- Purpose: Pin configuration driver for TI’s IODelay hardware block, aimed at DRA7. It converts DT `pinctrl-pin-array` data into per-pin delay programming and exposes it through the generic pinctrl/pinconf framework.
- Important symbols: `struct ti_iodelay_reg_data`, `ti_iodelay_reg_values`, `ti_iodelay_cfg`, `ti_iodelay_pingroup`, `ti_iodelay_device`; helpers `ti_iodelay_extract()`, `ti_iodelay_compute_dpe()`, `ti_iodelay_pinconf_set()`, `ti_iodelay_pinconf_init_dev()`, `ti_iodelay_dt_node_to_map()`, `ti_iodelay_alloc_pins()`; SoC data `dra7_iodelay_data`; match table `ti_iodelay_of_match`.
- Configuration model: Probe reads bootloader-initialized calibration registers, computes coarse/fine delay parameter equations (`cdpe`/`fdpe`), unlocks the global block, and later programs individual pin registers from DT-provided `<offset agnostic-delay gnostic-delay>` tuples. Groups are synthetic DT nodes, and the only accepted pinconf value is a dummy `PIN_CONFIG_END`.
- Dependencies: Linux regmap/MMIO, OF, property parsing, generic pinctrl core helpers from `../core.h` and `../devicetree.h`, and DRA7-specific register layout in `dra7_iodelay_data`.
- Integration role: Registers as `DRIVER_NAME = "ti-iodelay"` via `module_platform_driver`. It is not a mux driver; it registers only pinctrl and pinconf ops, then enables the pinctrl device so client nodes can apply delay groups from DT.
- Risks: Hardware programming is sensitive. Delay calculations truncate integer divisions intentionally, and coarse/fine overflow is only masked with warnings. The driver deliberately leaves per-pin values unlocked after programming to accommodate runtime use cases like MMC mode changes, which trades safety for flexibility. `ti_iodelay_alloc_pins()` computes pin count from `max_register` and register geometry; off-by-one assumptions here would corrupt pin indexing. Group configuration rejects anything except a single `PIN_CONFIG_END`, so misuse from non-DT callers is easy.
- Study notes: The critical flow is `probe` -> `pinconf_init_dev` -> calibration read/derive -> `dt_node_to_map` building generic groups -> `pinconf_group_set` replaying each `ti_iodelay_cfg`. Debugfs support is useful because it prints live register triplets and the stored agnostic/gnostic delays.

## `sources/bpf-next/drivers/pinctrl/uniphier/Kconfig`
- Purpose: Defines the UniPhier pinctrl driver menu and per-SoC build switches.
- Important symbols/configuration: top-level `menuconfig PINCTRL_UNIPHIER` with `depends on ARCH_UNIPHIER || COMPILE_TEST`, `OF && MFD_SYSCON`, `default ARCH_UNIPHIER`, `select PINMUX`, `select GENERIC_PINCONF`; subordinate boolean symbols for `LD4`, `PRO4`, `SLD8`, `PRO5`, `PXS2`, `LD6B`, `LD11`, `LD20`, `PXS3`, `NX1`.
- Dependencies: UniPhier pinctrl depends on device tree and a syscon-backed MFD interface; architecture defaults differ between older ARM and newer ARM64 variants.
- Integration role: Controls which SoC-specific UniPhier pinctrl translation units are built on top of the shared core.
- Risks: All child SoC options are simple `bool`s with architecture defaults but no explicit dependency on the parent beyond the `if PINCTRL_UNIPHIER` block; maintenance must keep SoC list synchronized with the Makefile and source files.
- Study notes: The menu cleanly separates the shared infrastructure symbol from per-SoC tables, unlike TI’s single-driver configuration.

## `sources/bpf-next/drivers/pinctrl/uniphier/Makefile`
- Purpose: Kbuild manifest for UniPhier pinctrl sources.
- Important symbols/configuration: unconditional core build `obj-y += pinctrl-uniphier-core.o`; conditional per-SoC objects keyed by each `CONFIG_PINCTRL_UNIPHIER_*` symbol.
- Dependencies: Assumes the shared core is always needed when the directory is built, while SoC table files are optional.
- Integration role: Encodes the split architecture of UniPhier pinctrl support: one common core plus many SoC-specific frontends.
- Risks: The unconditional `obj-y` core means directory inclusion must already be correctly gated elsewhere; otherwise unused core code still builds. Symbol/file drift between this Makefile and Kconfig is the main maintenance hazard.
- Study notes: The one-to-one mapping between Kconfig entries and SoC object files makes the layering explicit and easy to trace.
