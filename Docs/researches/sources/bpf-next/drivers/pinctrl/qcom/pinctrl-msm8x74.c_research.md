# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8x74.c

Source group: `group-003029-0926ad7f34a0`
Grouped report: `Docs/researches/groups/group-003029-0926ad7f34a0_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8x74.c`
- Purpose: Older Qualcomm pinctrl driver for the MSM8x74/MSM8974 family, describing GPIOs plus dedicated SDC and HSIC pads.
- Important symbols/config: `PINGROUP()` is smaller here: 8 mux slots, register stride `0x10`, and `intr_target_kpss_val = 4`. `SDC_PINGROUP()` models fixed SD pins; `HSIC_PINGROUP()` is special, exposing only `gpio` and `hsic_ctl` with mux bit `25`.
- Data model: `msm8x74_pins` contains GPIO `0..145` plus SDC1/SDC2/HSIC pins `146..153`; `NUM_GPIO_PINGROUPS` is `146`, so only GPIO pads are counted as gpios. The enum and function/group tables cover BLSP, MI2S, HDMI/eDP, GRFC, WLAN/BT/FM, and HSIC.
- Dependencies/integration: shared `pinctrl-msm.h`, DT compatible `qcom,msm8974-pinctrl`, and common `msm_pinctrl_probe()`. Registration is standard platform-driver plus `arch_initcall`.
- Wake/ABI relevance: `msm8x74_mpm_map[]` maps wake GPIOs to MPM lines; dedicated SDC/HSIC register offsets (`0x2044`, `0x2048`, `0x2050`, `0x2054`) are fixed hardware programming details.
- Risks/study notes: the in-file `TODO` explicitly says the mux coverage is incomplete, so this file is not a full SoC function inventory. That makes absence-of-function conclusions unsafe. Also note the filename vs compatible mismatch: code file is `msm8x74`, DT string is `msm8974`, which is intentional naming history to remember when tracing bindings.
