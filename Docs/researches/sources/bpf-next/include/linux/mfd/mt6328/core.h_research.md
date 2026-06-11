# Research: sources/bpf-next/include/linux/mfd/mt6328/core.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6328/core.h`
- Purpose: MT6328 PMIC interrupt status numbering across three status banks.
- Important symbols: `enum mt6328_irq_status_numbers` with bank-aligned jumps at 16 and 32 for overcurrent, charger/OV, FG, and speaker-related events.
- Dependencies/integration: standalone header for IRQ mapping logic.
- Risks: footer comment says `__MFD_MT6323_CORE_H__` instead of MT6328, indicating a copy/paste mistake in the comment; harmless to compilation but a maintenance smell.
- Study notes: naming suggests this PMIC integrates key events, charger state, fuel-gauge thresholds, and several rail overcurrent sources in one IRQ space.
