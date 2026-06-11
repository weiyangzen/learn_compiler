# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8960.c

Source group: `group-003028-5960ea8efdd2`
Grouped report: `Docs/researches/groups/group-003028-5960ea8efdd2_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8960.c`
- Purpose: older-generation Qualcomm pinctrl description for `msm8960`, with a different TLMM register layout and interrupt register model than later parts.
- Important symbols: `msm8960_pins` defines 152 GPIOs plus SDC1/SDC3 pads; `PINGROUP` here uses `0x1000 + 0x10 * id` register spacing, adds `.intr_target_reg = 0x400 + 0x4 * id`, sets `.intr_ack_high = 1`, and uses `intr_detection_width = 1`, all of which differ from the later `0x1000 * id` style.
- Function/model tables: `enum msm8960_functions` focuses on GSBI, SSBI, HDMI, MI2S, TSIF, USB FS, VFE camera timers, SDC2/4/5, and related legacy block names. `msm8960_groups[]` uses `PINGROUP(... f1..f11)` with 12 mux choices per GPIO, more than the 10-choice newer layouts.
- Dependencies: same shared `pinctrl-msm.h` core, plus explicit include of `<linux/pinctrl/pinmux.h>`; OF/platform/module driver flow is standard.
- Integration role: `msm8960_pinctrl` conveys SoC-specific pin layout into the shared Qualcomm driver; compatible string is `"qcom,msm8960-pinctrl"`.
- Risks/study notes: do not generalize from later Qualcomm files when reading this one. The register geometry, interrupt target register, and function naming scheme (`gsbi*`, `ssbi*`, `vfe_camif_timer*`) are materially different. The large number of `NA` slots means the enum/table ordering is especially important.
