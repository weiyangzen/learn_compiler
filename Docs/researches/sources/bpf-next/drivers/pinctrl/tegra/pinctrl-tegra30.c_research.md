# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra30.c

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra30.c`
- Purpose: Tegra30 pinctrl SoC table. It defines the older Tegra30 pin namespace, mux options, and shared drive groups for the common Tegra backend.
- Important symbols: `_GPIO`, `_PIN`, `NUM_GPIOS`, `tegra30_pins[]`, large set of single-pin `*_pins[]`, grouped electrical domains like `drive_ao1_pins[]`, `drive_lcd2_pins[]`, `enum tegra_mux`, `tegra30_functions[]`, `PINGROUP(...)`, `DRV_PINGROUP(...)`, `tegra30_groups[]`, `tegra30_pinctrl`.
- Configuration model: Each `PINGROUP` encodes four mux choices plus standard pinconf bits: mux, pull-up/down, tristate, input-enable, optional open-drain, and optional IO reset. Electrical tuning is not per-pin; `DRV_PINGROUP` entries describe shared drive domains spanning multiple pins, with HSM/Schmitt/low-power mode and drive/slew controls.
- Dependencies: Linux platform/of/pinctrl headers plus Tegra shared core. `gpio_compatible = "nvidia,tegra30-gpio"` ties numbering to the GPIO driver.
- Integration role: Provides the `"nvidia,tegra30-pinmux"` match entry and registers the platform driver at boot via `arch_initcall`. The common Tegra backend interprets these tables to expose functions/groups to DT pinctrl consumers.
- Risks: Shared drive groups couple unrelated pins electrically, so a bad domain definition affects several pads at once. Several mux options include `INVALID`, `RSVD*`, or overloaded peripheral alternatives (`SPI2`/`SPI2_ALT`, multiple `VI_ALT*`), which means DT mistakes can still pick syntactically valid but semantically wrong configurations.
- Study notes: Compared with Tegra210, Tegra30 has a simpler feature model: `hsm_in_mux`, `schmitt_in_mux`, and `drvtype_in_mux` are all false, and drive settings are more explicitly domain-based. The file is a good example of how older Tegra pinmux generations were organized around broad pad groups.
