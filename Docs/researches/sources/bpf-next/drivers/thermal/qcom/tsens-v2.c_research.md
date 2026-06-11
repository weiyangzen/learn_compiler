# Research: sources/bpf-next/drivers/thermal/qcom/tsens-v2.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/tsens-v2.c`
- Purpose: TSENS v2 backend for newer Qualcomm/IPQ designs, including critical IRQ support, watchdog regfields, and conversion-register programming for no-RPM platforms.
- Important symbols/configuration: v2 SROT/TM registers and regfields, `tsens_v2_calibration()`, `tsens_v2_calibrate_sensor()`, `init_tsens_v2_no_rpm()`, feature sets `tsens_v2_feat`, `ipq8074_feat`, `ipq5332_feat`, and platform data `data_ipq5332`/`data_ipq5424`.
- Dependencies/integration: common TSENS core, nvmem cells (`mode`, `base0`, `base1`, and per-sensor `tsens_sens%d_off`), regmap, and thermal IRQ handling provided in `tsens.c`.
- Risks/study notes: calibration for no-RPM variants appears mandatory from visible code; `tsens_v2_calibrate_sensor()` writes the conversion register without checking the return value, so MMIO/regmap write failure would not propagate; hardware IDs for ipq53xx/ipq5424 are non-zero high sensor numbers.
