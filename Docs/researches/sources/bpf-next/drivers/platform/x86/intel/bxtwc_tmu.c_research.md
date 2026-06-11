# Research: sources/bpf-next/drivers/platform/x86/intel/bxtwc_tmu.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/bxtwc_tmu.c`
- Purpose: Broxton Whiskey Cove PMIC TMU interrupt driver for alarm wake support.
- Important symbols: IRQ handler reads/acks `BXTWC_TMUIRQ`; probe unmasks wake/system alarm bits; suspend/resume toggle `enable_irq_wake()`.
- Dependencies/integration: parent `intel_soc_pmic` provides `regmap`; platform IRQ and PM sleep hooks.
- Risks/study notes: driver mostly handles interrupt plumbing, not higher-level alarm programming; remove path remasks both first- and second-level TMU interrupt sources.
