# Research: sources/bpf-next/drivers/thermal/qcom/tsens-v1.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/tsens-v1.c`
- Purpose: TSENS v1.x backend and platform data for msm8937/msm8956/msm8976/qcs404 plus “no RPM” variants such as ipq5018.
- Important symbols/configuration: `tsens_qcs404_nvmem`, `calibrate_v1()`, `init_8956()`, `init_tsens_v1_no_rpm()`, `tsens_v1_feat`, `tsens_v1_no_rpm_feat`, and `tsens_v1_regfields`.
- Dependencies/integration: ties into the common TSENS core; uses both generic calibration (`tsens_calibrate_common`) and legacy-blob fallback; relies on regmap-field access to versioned SROT/TM layout.
- Risks/study notes: no-RPM init explicitly resets, enables, and starts sensors in software; only some SoCs provide hardcoded slope overrides, while others trust generic calibration; like v0.1, sparse `hw_ids` are part of platform identity.
