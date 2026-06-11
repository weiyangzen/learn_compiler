# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-dove.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-dove.c`
- Purpose: Dove-specific pinctrl driver for a non-uniform mux architecture where some functions are in normal MPP registers, some in PMU signal-select registers, some in an MPP4 bitfield, and some in global-config/syscon registers.
- Important symbols/config: register-offset macros (`MPP4_REGS_OFFS`, `PMU_REGS_OFFS`, `GC_REGS_OFFS`), custom control ops such as `dove_pmu_mpp_ctrl_*`, `dove_mpp4_ctrl_*`, `dove_audio1_ctrl_*`, `dove_twsi_ctrl_*`, control table `dove_mpp_controls[]`, and mixed-function `dove_mpp_modes[]`.
- Dependencies: requires clock access (`devm_clk_get()`), direct MMIO resources, optional explicit DT resources for MPP4/PMU/global-config, and fallback to `syscon_regmap_lookup_by_compatible("marvell,dove-global-config")` or hardcoded internal offsets.
- Integration role: richest MVEBU front-end here; it prepares per-control base pointers itself, wires nonstandard get/set/gpio hooks into the generic MVEBU core, then calls `mvebu_pinctrl_probe()` directly instead of the simple MMIO helper.
- Risks: heavy reliance on static globals (`mpp4_base`, `pmu_base`, `gconfmap`, `clk`) makes this effectively single-instance; fallback to hardcoded offsets is firmware-compatible but fragile; `clk_prepare_enable()` is not balanced on successful remove because this is a builtin driver with no remove path shown.
- Study notes: this is the best file for understanding how `struct mvebu_mpp_ctrl` can represent non-pin muxables and custom GPIO-eligibility logic, especially `dove_audio1_ctrl_gpio_req()` and `dove_audio1_ctrl_gpio_dir()`.
