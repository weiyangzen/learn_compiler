# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra.c

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra.c`
- Purpose: shared Tegra pinctrl backend implementing DT-to-map translation, mux selection, group-based pinconf, GPIO handoff, parked-bit clearing, suspend/resume register save-restore, and generic probe flow.
- Important symbols/configuration: register accessors (`pmx_readl`, `pmx_writel`), DT property map `cfg_params[]`, mux ops (`tegra_pinctrl_set_mux`), GPIO ownership transition (`tegra_pinctrl_gpio_request_enable` / `gpio_disable_free`), pinconf register resolver `tegra_pinconf_reg()`, group get/set logic, PM callbacks, and `tegra_pinctrl_probe()`.
- Dependencies: Linux pinctrl core, pinctrl-utils, DT parsing helpers, platform resources, PM framework; SoC-specific register metadata comes from `struct tegra_pinctrl_soc_data` and `struct tegra_pingroup`.
- Integration role: reusable engine consumed by SoC files like Tegra114/Tegra124; it turns static tables into a registered pinctrl device and optional GPIO range.
- Risks: `pin_config_get/set` for individual pins are intentionally unsupported, so all config is group-based. `cfg_params[]` maps `"nvidia,io-hv"` to `TEGRA_PINCONF_PARAM_RCV_SEL`, which is a notable alias that could confuse readers. Function selection assumes four mux slots per group (`funcs[4]`) and encodes the slot index directly into hardware.
- Study notes: Tegra separates mux/pull/tri-state/drive registers per group, and some parameters may live in either mux or drive registers depending on SoC flags. Backup buffer sizing sums memory resource sizes and stores raw register images for noirq suspend/resume.
