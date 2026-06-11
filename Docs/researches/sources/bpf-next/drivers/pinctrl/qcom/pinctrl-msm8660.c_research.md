# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8660.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8660.c`
- Legacy TLMM description for MSM8660 with 173 GPIO pingroups plus SDC3/SDC4 dedicated pads. The mux model is bus-centric: GSBI, EBI2, LCDC, HDMI, I2S/MI2S/PCM, USB FS, SDC, TSIF, and debug clocks.
- `PINGROUP()` reflects older hardware: separate `intr_target_reg`, `intr_ack_high = 1`, and `intr_detection_width = 1`. That means the generic backend’s software dual-edge logic is relevant here. `SDC_PINGROUP()` uses fixed control registers for SDC3/4.
- Declarative content includes a large `enum msm8660_functions`, `*_groups[]` arrays, `msm8660_functions[]`, and `msm8660_groups[]`. Some functions such as `gsbi1_spi_cs1_n` / `cs2a_n` / `cs2b_n` / `cs3_n` have empty group arrays, so they exist symbolically but have no routable pads in this file.
- Integration is standard: `msm8660_pinctrl` provides `.ngpios = 173`, probe forwards to `msm_pinctrl_probe()`, and OF match is `"qcom,msm8660-pinctrl"`.
- Risks: very large legacy mux surfaces are easy to misencode, empty function-group arrays may surprise consumers, and no wakeirq map is provided. Study note: this file is useful for comparing how older Qualcomm TLMM hardware differed in interrupt routing and bus multiplexing style.
