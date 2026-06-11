# Research: sources/bpf-next/drivers/thermal/qcom/tsens-v0_1.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/tsens-v0_1.c`
- Purpose: TSENS v0.1 backend plus SoC-specific calibration parsers and initialization constants for 8226/8909/8916/8939/8974/9607.
- Important symbols/configuration: legacy blob descriptions `tsens_8916_nvmem`, `tsens_8974_nvmem`, `tsens_8974_backup_nvmem`; `calibrate_8916()`, `calibrate_8974()`; SoC-specific init functions that assign slopes and calibration offsets; `data_*` platform descriptors.
- Dependencies/integration: uses common TSENS calibration helpers and qfprom/nvmem access; exposes register-field layout through `tsens_v0_1_regfields`.
- Risks/study notes: calibration layout handling is very bit-packed and easy to break; 8974 has extra fixups (`fixup_8974_points()`) after decoding; several SoCs use sparse `hw_ids`, so sensor index and hardware sensor number are not always the same.
