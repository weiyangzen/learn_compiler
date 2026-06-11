# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-apq8064.c

Source group: `group-003025-5bb0be1cb435`
Grouped report: `Docs/researches/groups/group-003025-5bb0be1cb435_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-apq8064.c`
- Purpose: SoC-specific Qualcomm APQ8064 pinctrl driver. It describes 90 GPIO pins plus 6 dedicated SDC pins, all muxable functions, register layout, and the DT-facing platform driver.
- Important symbols/configuration: `apq8064_pins`, `apq8064_functions`, `apq8064_groups`, `apq8064_pinctrl`; `PINGROUP()` encodes GPIO register spacing at `0x1000 + 0x10 * id` and interrupt routing via `intr_target_reg = 0x400 + 0x4 * id`; `SDC_PINGROUP()` models fixed-function SDC pads with only pull/drive control. `NUM_GPIO_PINGROUPS` is `90`.
- Dependencies: Linux module / OF / platform-driver glue plus `pinctrl-msm.h`, which supplies `msm_pinctrl_probe()` and the Qualcomm pinctrl helper macros/structs (`PINCTRL_PINGROUP`, `APQ_PIN_FUNCTION`, `struct msm_pingroup`, `struct msm_pinctrl_soc_data`).
- Integration role: Registers `qcom,apq8064-pinctrl` at `arch_initcall` time and hands the static SoC description to the shared MSM pinctrl core in `apq8064_pinctrl_probe()`.
- Risks: `cam_mclk_groups` is written as `"gpio4" "gpio5"` with no comma, so C concatenates it into a single `"gpio4gpio5"` string; that is a visible table bug. The rest of the file is heavily table-driven, so pin/function mismatches are easy to introduce and hard to detect without board testing.
- Study notes: Read it in this order: function enum `APQ_MUX_*` -> `*_groups[]` string lists -> `apq8064_functions[]` -> `apq8064_groups[]`. APQ8064 exposes many overlapping GSBI, audio, HDMI, WLAN, and SDC mux options on a small GPIO bank, so conflicts are encoded almost entirely in the `PINGROUP(...)` rows.
