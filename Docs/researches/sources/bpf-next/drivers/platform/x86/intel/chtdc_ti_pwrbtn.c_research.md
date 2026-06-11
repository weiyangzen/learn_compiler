# Research: sources/bpf-next/drivers/platform/x86/intel/chtdc_ti_pwrbtn.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/chtdc_ti_pwrbtn.c`
- Purpose: Dollar Cove TI PMIC power-button input driver.
- Important symbols: threaded IRQ reads `CHTDC_TI_SIRQ_REG`, reports `KEY_POWER` press/release via `SIRQ_PWRBTN_REL`.
- Dependencies/integration: parent PMIC regmap, input subsystem, wake IRQ helpers.
- Risks/study notes: driver stores regmap in `dev->drvdata` rather than a dedicated struct; error handling is minimal but straightforward.
