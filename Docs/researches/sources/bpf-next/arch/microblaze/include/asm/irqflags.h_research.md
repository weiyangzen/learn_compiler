# Research: sources/bpf-next/arch/microblaze/include/asm/irqflags.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/irqflags.h`
Purpose: local IRQ save/restore/enable/disable primitives, with alternate implementations depending on whether MSR set/clear instructions exist. Risk/study note: comments already flag a potential concern about using `r0` implicitly in some asm forms; otherwise this is the core interrupt-state ABI.
