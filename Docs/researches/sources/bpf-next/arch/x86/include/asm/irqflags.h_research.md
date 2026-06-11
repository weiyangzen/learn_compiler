# Research: sources/bpf-next/arch/x86/include/asm/irqflags.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/irqflags.h`
Defines native interrupt flag save/restore, CLI/STI/HLT helpers, and the paravirt/non-paravirt arch-local IRQ operations. It is foundational low-level control code; the important study note is how saved flags drive restore semantics and how idle paths clear CPU buffers before halting.
