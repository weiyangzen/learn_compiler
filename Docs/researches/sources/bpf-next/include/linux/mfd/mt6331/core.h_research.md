# Research: sources/bpf-next/include/linux/mfd/mt6331/core.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6331/core.h`
- Purpose: MT6331 PMIC interrupt numbering plus derived constants describing how IRQs are split across control registers.
- Important symbols: `enum mt6331_irq_status_numbers`, `MT6331_IRQ_CON0_BASE/BITS`, and `MT6331_IRQ_CON1_BASE/BITS`.
- Dependencies/integration: likely used by regmap-IRQ setup or a custom IRQ demuxer.
- Risks: `MT6331_IRQ_CON1_BITS` references `MT6331_IRQ_STATUS_VDFS11_OC`, but the enum defines `MT6331_IRQ_STATUS_VDVFS11_OC`; this visible typo would break compilation or produce an unresolved macro.
- Study notes: the base/bits macros show the intended two-bank layout even though the second-bank macro currently appears malformed.
