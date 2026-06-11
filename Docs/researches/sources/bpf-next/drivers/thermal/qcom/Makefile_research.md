# Research: sources/bpf-next/drivers/thermal/qcom/Makefile

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/Makefile`
- Purpose: build wiring for Qualcomm thermal drivers.
- Important symbols/configuration: aggregates `qcom_tsens.o` from `tsens.o`, `tsens-v2.o`, `tsens-v1.o`, `tsens-v0_1.o`, and `tsens-8960.o`; separately builds `qcom-spmi-adc-tm5.o`, `qcom-spmi-temp-alarm.o`, and `lmh.o`.
- Dependencies/integration: directly mirrors the Kconfig symbols in the same directory.
- Risks/study notes: TSENS is intentionally split into a common core plus version files; understanding behavior usually requires reading both `tsens.c` and the matched version backend.
