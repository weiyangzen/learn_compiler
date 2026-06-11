# Research: sources/bpf-next/drivers/thermal/qcom/Kconfig

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/Kconfig`
- Purpose: Kconfig surface for Qualcomm thermal drivers.
- Important symbols/configuration: `QCOM_TSENS`, `QCOM_SPMI_ADC_TM5`, `QCOM_SPMI_TEMP_ALARM`, and `QCOM_LMH`, with their dependency/select relationships.
- Dependencies/integration: ties TSENS to `NVMEM_QCOM_QFPROM`; SPMI PMIC thermal blocks to `OF`, `SPMI`, `IIO`, and `REGMAP_SPMI`; LMH to `QCOM_SCM`.
- Risks/study notes: build enablement is feature-gated quite differently per driver, which matters when tracking why a given object is or is not built in a defconfig.
