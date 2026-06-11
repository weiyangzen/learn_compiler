# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8994.c

Source group: `group-003028-5960ea8efdd2`
Grouped report: `Docs/researches/groups/group-003028-5960ea8efdd2_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8994.c`
- Purpose: high-end Qualcomm TLMM database for `msm8994`, also matching `"qcom,msm8992-pinctrl"` with the same driver data.
- Important symbols: `msm8994_pins` contains 146 GPIOs plus SDC1/2/3 pads; `PINGROUP` uses the older-style `0x1000 + 0x10 * id` layout with 12 mux slots per GPIO; `NUM_GPIO_PINGROUPS` is `146`.
- Function/model tables: `enum msm8994_functions` is extremely broad, covering BLSP1-12 serial blocks, many UIM variants, CCI, QDSS CTI/debug lines, multiple MI2S buses, PCIe, HDMI, TSIF, LTE/GPS/GSM signals, and SDC4. `msm8994_functions[]` and `msm8994_groups[]` are the central mux map.
- Dependencies: shared Qualcomm core and standard kernel platform driver framework; one driver serves two OF compatibles through `msm8994_pinctrl_of_match[]`.
- Integration role: purely declarative SoC data passed through `msm8994_pinctrl_probe()` into `msm_pinctrl_probe()`. The common core likely exports pinctrl, pinmux, and GPIO/IRQ behavior based on this metadata.
- Risks/study notes: this file has extensive overlap and aliasing, especially among BLSP, UIM, QDSS, and audio buses. Because it supports both `msm8992` and `msm8994` bindings without separate data structures, compatibility assumptions should be checked carefully. The older register-layout macro also differs from the later `0x1000 * id` family, so reuse across files is not mechanical.
