# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8917.c

Source group: `group-003028-5960ea8efdd2`
Grouped report: `Docs/researches/groups/group-003028-5960ea8efdd2_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8917.c`
- Purpose: newer Qualcomm pinctrl description for `msm8917`/`msm8937`, again as a static TLMM metadata file for the common core.
- Important symbols: `msm8917_pins` exposes 134 GPIOs plus SDC/QDSD pins 134-146, including `SDC1_RCLK`; `PINGROUP` uses the same `0x1000 * id` register stride as other later MSM parts; `msm8917_pinctrl.ngpios = 134`.
- Function/model tables: `enum msm8917_functions` is much broader than `msm8916`, adding many camera/audio/debug/WCSS/NFC/fingerprint-related muxes; `_groups[]` arrays and `msm8917_groups[]` encode per-pin alternatives. The placeholder enumerator/function token `msm_mux__` / `_` is used to fill unused mux slots.
- Dependencies: same shared dependency on `pinctrl-msm.h` and Linux platform driver registration; `MODULE_DEVICE_TABLE` is declared immediately after the OF match table.
- Integration role: compatible string is `"qcom,msm8917-pinctrl"`; `MODULE_DESCRIPTION` explicitly says `msm8917/msm8937`, so one table appears to serve both compatible hardware families via the same driver binding.
- Risks/study notes: the file is dense and copy/paste prone. Pay attention to naming consistency between enum tokens and `_groups[]` arrays, especially the CTI names (`qdss_cti_*`) and compound names like `atest_combodac_to_gpio_native`. Also note that many GPIOs `59-64`, `93`, `100+` are sparse or empty in `msm8917_groups[]`, which is normal but easy to misread as missing data.
