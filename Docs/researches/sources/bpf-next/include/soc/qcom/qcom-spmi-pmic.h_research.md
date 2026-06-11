# Research: sources/bpf-next/include/soc/qcom/qcom-spmi-pmic.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/qcom-spmi-pmic.h`
- Purpose: identifiers and revision metadata for Qualcomm SPMI PMIC devices.
- Important symbols: large list of `*_SUBTYPE` constants, foundry/fab IDs, `struct qcom_spmi_pmic`, and `qcom_pmic_get()`.
- Dependencies: `<linux/device.h>`.
- Integration role: common PMIC identification layer for downstream/regulator/RTC/MFD-style drivers to branch on PMIC family and revision.
- Risks: subtype space is manual and sparse; callers should not assume continuity. The structure exposes raw revision fields, so policy is left entirely to consumers.
- Study notes: useful as a central subtype catalog; pair with call sites to see which fields are actually used for quirks.
