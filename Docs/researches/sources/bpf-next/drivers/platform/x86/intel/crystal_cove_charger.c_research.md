# Research: sources/bpf-next/drivers/platform/x86/intel/crystal_cove_charger.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/crystal_cove_charger.c`
- Purpose: passes through Crystal Cove PMIC external-charger interrupt as a nested Linux IRQ.
- Important symbols: custom `irq_chip` with bus lock/sync unlock writing `MCHGRIRQ_REG`; linear irqdomain with one child IRQ; top handler acks `CHGRIRQ_REG`.
- Dependencies/integration: PMIC regmap, irqdomain, nested IRQ infrastructure, platform IRQ.
- Risks/study notes: this is not a charger/power-supply driver; correctness depends on masking second-level IRQ before enabling first-level IRQ.
