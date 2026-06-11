# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra210.c

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra210.c`
- Purpose: SoC data table for the Tegra210 pinctrl driver. It does not implement pinctrl logic itself; it enumerates pins, pin groups, mux functions, drive groups, register offsets/bitfields, and binds them to the generic Tegra pinctrl core via `tegra_pinctrl_probe()`.
- Important symbols: `_GPIO`, `_PIN`, `NUM_GPIOS`, `tegra210_pins[]`, many `*_pins[]` one-pin groups, `enum tegra_mux`, `tegra210_functions[]`, `PINGROUP(...)`, `DRV_PINGROUP(...)`, `tegra210_groups[]`, `tegra210_pinctrl`.
- Configuration model: GPIO-capable pins are numbered first to match the GPIO driver (`gpio_compatible = "nvidia,tegra210-gpio"`), then non-GPIO pins are appended. `PINGROUP` entries describe mux register offset, pull-up/down, tristate, input, open-drain, high-voltage receiver, Schmitt, drive type, LPDR, and optional drive-strength register layout. `DRV_PINGROUP` creates pure drive-strength-only groups for shared electrical tuning.
- Dependencies: Linux pinctrl/platform/of headers plus Tegra shared core in `pinctrl-tegra.h`; runtime integration depends on `tegra_pinctrl_probe()` and `tegra_pinctrl_pm`.
- Integration role: Supplies the compatible string `"nvidia,tegra210-pinmux"` and a `platform_driver` registered at `arch_initcall`, so DT probing selects this SoC description and the common Tegra backend exposes groups/functions to the pinctrl framework.
- Risks: The file is heavily macro/data driven; any wrong register offset, bank, bit position, or mismatched `*_pins[]` array silently misprograms hardware. Empty drive groups such as `drive_sdmmc2_pins[]`/`drive_sdmmc4_pins[]` indicate placeholders that still get `DRV_PINGROUP` entries, so consumers must rely on hardware/DT correctness rather than compile-time validation.
- Study notes: Tegra210 adds more mux metadata than older Tegra parts (`hsm_in_mux`, `schmitt_in_mux`, `drvtype_in_mux` all true). Good reading path is `tegra210_pinctrl` -> `tegra210_groups[]` -> `PINGROUP` macro expansion to understand how DT group names map to concrete register programming.
