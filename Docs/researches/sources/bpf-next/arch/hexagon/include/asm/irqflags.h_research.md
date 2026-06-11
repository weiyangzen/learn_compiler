# Research: sources/bpf-next/arch/hexagon/include/asm/irqflags.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/irqflags.h`
Implements local IRQ save/restore/enable/disable and interrupt-state queries using VM hypercalls (`__vmgetie`, `__vmsetie`). This is the interrupt-control layer for Hexagon-on-VM; study note is that IRQ state is modeled as a simple enable bit.
