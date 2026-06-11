# Research: sources/bpf-next/drivers/platform/x86/intel/mrfld_pwrbtn.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/mrfld_pwrbtn.c`
- Purpose: Merrifield/Basin Cove PMIC power-button input driver.
- Important symbols: IRQ handler reads `BCOVE_PBSTATUS`, reports `KEY_POWER`, then unmasks PMIC IRQ bits; probe enables wake IRQ.
- Dependencies/integration: Intel PMIC regmap and PMIC-specific register definitions, input subsystem, wake IRQ helpers.
- Risks/study notes: threaded IRQ is shared; explicit PMIC unmasking in handler/probe is required for repeated button delivery.
