# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8226.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8226.c`
- TLMM description for MSM8226 with 117 GPIO-capable groups plus 6 dedicated SDC pad descriptors. The file is intentionally partial: the comment explicitly says the rest of the functions and pingroup entries still need to be added.
- `PINGROUP()` encodes an 8-function mux space with the older `0x1000 + 0x10 * id` layout and standard 2-bit interrupt detection. `SDC_PINGROUP()` covers the two SD controllers as fixed pads with only pull/drive settings.
- Important symbols are `enum msm8226_functions`, the `*_groups[]` arrays for BLSP/camera/audio/WLAN, `msm8226_groups[]`, and `msm8226_mpm_map[]`. `MSM_GPIO_PIN_FUNCTION(gpio)` is registered alongside the smaller set of alternate functions.
- Integration role: `msm8226_pinctrl` sets `.ngpios = 117` and a wakeirq map, then probe delegates to the generic `msm_pinctrl_probe()`. OF binding is `"qcom,msm8226-pinctrl"`.
- Risks are obvious from the source: the mux model is incomplete, many GPIOs are `NA` only, and consumers needing unmodeled functions cannot be represented. Study note: this file shows the minimal data needed to get a partially useful Qualcomm TLMM driver upstream.
