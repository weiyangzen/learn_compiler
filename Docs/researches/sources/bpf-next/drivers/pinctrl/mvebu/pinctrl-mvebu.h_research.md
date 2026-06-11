# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-mvebu.h

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-mvebu.h`
- Purpose: shared ABI/header for MVEBU front-end drivers and the common core.
- Important symbols: `struct mvebu_mpp_ctrl_data`, `struct mvebu_mpp_ctrl`, `struct mvebu_mpp_ctrl_setting`, `struct mvebu_mpp_mode`, `struct mvebu_pinctrl_soc_info`; builder macros `MPP_FUNC_CTRL`, `MPP_FUNC_GPIO_CTRL`, `MPP_VAR_FUNCTION`, `MPP_FUNCTION`, `MPP_MODE`, `MPP_GPIO_RANGE`.
- Dependencies/config: depends on `struct regmap`, `struct pinctrl_gpio_range`, and Linux types/bools; function prototypes expose both raw backends and simplified probe helpers.
- Integration role: this header is the contract between SoC descriptor files and `pinctrl-mvebu.c`; almost all per-SoC code is assembled with the macros here.
- Risks: `variant` fields are only `u8`, so front-end variant schemes must stay within 8 bits; macro-generated `pins` arrays are embedded compound literals, so users rely on static storage lifetime from file-scope initializers.
- Study notes: `MPP_VAR_FUNCTION()` hides subnames when `CONFIG_DEBUG_FS` is off, so subname strings are debug-only metadata rather than functional identifiers.
