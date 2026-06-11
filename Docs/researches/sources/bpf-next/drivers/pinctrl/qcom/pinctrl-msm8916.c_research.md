# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8916.c

Source group: `group-003028-5960ea8efdd2`
Grouped report: `Docs/researches/groups/group-003028-5960ea8efdd2_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8916.c`
- Purpose: Qualcomm TLMM/pinctrl description for `msm8916`; this file is mostly a static SoC database consumed by the shared `pinctrl-msm` core.
- Important symbols: `msm8916_pins` defines 122 GPIOs plus SDC/QDSD pins 122-133; `PINGROUP` encodes per-GPIO register layout at `0x1000 * id`; `SDC_PINGROUP` describes non-GPIO SD/eMMC-style pads with only pull/drive fields.
- Function/model tables: `enum msm8916_functions`, many `*_groups[]` arrays, `msm8916_functions[]`, and `msm8916_groups[]` together map mux names to legal pins and mux-slot order. `NUM_GPIO_PINGROUPS` is `122`, matching GPIO count.
- Dependencies: relies on `pinctrl-msm.h` macros/types (`MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, `PINCTRL_PINGROUP`, `msm_pinctrl_probe`) plus Linux platform/OF/module infrastructure.
- Integration role: `msm8916_pinctrl` is passed from `msm8916_pinctrl_probe()` into the generic Qualcomm pinctrl core; OF bind is `"qcom,msm8916-pinctrl"`.
- Risks/study notes: this is table-driven, so correctness depends on exact alignment between enum entries, group-name arrays, and `PINGROUP()` mux slot ordering. Many GPIOs are `NA`-heavy, and some multifunction pins overlap heavily (`qdss_*`, `atest_*`, BLSP), making copy/paste or off-by-one errors the main maintenance hazard.
