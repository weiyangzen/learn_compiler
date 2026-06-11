# Research: sources/bpf-next/arch/xtensa/include/asm/irqflags.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/irqflags.h`
Purpose: local interrupt save/restore/disable helpers.
Key pieces: reads/writes `ps`, uses `rsil` to raise interrupt level, has `XTENSA_FAKE_NMI` special handling, and defines `arch_irqs_disabled_flags()`.
Integration/risk/study: interrupt state is encoded by PS level/EXCM bits rather than a single flag; fake-NMI mode adds nontrivial conditional behavior.
