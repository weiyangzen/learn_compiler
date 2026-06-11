# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8909.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8909.c`
- TLMM description for MSM8909 with 113 GPIO groups and 12 dedicated SDC/QDSD pads. It models a broad mix of low-end modem, audio, camera, BLSP, UIM, WCSS, QDSS, and analog test signals.
- `PINGROUP()` uses a `REG_SIZE` stride of `0x1000` and a 10-function mux table; `SDC_QDSD_PINGROUP()` handles the non-GPIO SD/QDSD pads. The function enum is extensive and includes many debug/atest and power-state signals.
- Important data objects are the large set of `*_groups[]` arrays, `msm8909_functions[]`, `msm8909_groups[]`, and `msm8909_mpm_map[]`. `msm8909_pinctrl` sets `.ngpios = 113` and provides a wakeirq map for the generic wake-parent path.
- Integration is conventional: OF match `"qcom,msm8909-tlmm"`, probe wrapper calling `msm_pinctrl_probe()`, and no custom runtime code beyond the data tables.
- Risks: this is heavily table-driven and easy to get wrong; several pins have many mutually exclusive debug/test roles; and there is at least one visible oddity in the data (`ebi2_lcd_groups[]` repeats `"gpio24"`). Study note: compare this with `pinctrl-mdm9607.c` to see how related low-end Qualcomm TLMM descriptions vary mainly in mux inventory, not backend mechanics.
