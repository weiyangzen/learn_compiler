# Research: sources/bpf-next/drivers/thermal/qcom/tsens-8960.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/tsens-8960.c`
- Purpose: backend for very old Qualcomm TSENS v0 hardware (msm8960/ipq8064 lineage), including init, suspend/resume, sensor enable, and one-point calibration.
- Important symbols/configuration: legacy register addresses (`CONFIG_ADDR`, `CNTL_ADDR`, `THRESHOLD_ADDR`, `INT_STATUS_ADDR`), per-sensor slope table `tsens_msm8960_slope[]`, `ops_8960`, `tsens_8960_regfields`, and `data_8960`.
- Dependencies/integration: plugs into the common TSENS core via `tsens_ops`, regmap fields, and calibration helpers (`qfprom_read()`, `compute_intercept_slope()`).
- Risks/study notes: the comment documents a hardware bug where sensors `6..10` must be enabled together; thresholds are shared differently from newer IP; calibration is one-point only and falls back from `"calib"` to `"calib_backup"`.
