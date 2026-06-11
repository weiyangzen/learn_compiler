# Research: sources/bpf-next/arch/arc/include/asm/irqflags-compact.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/irqflags-compact.h`
ARCompact IRQ flag control. It manipulates `status32` bits directly, optionally supports two interrupt levels, and exports C/asm save/restore/enable/disable helpers with memory clobbers. Integration role mirrors the ARCv2 version but with different hardware semantics. Risk: dual-level IRQ handling changes disabled-state logic and entry assumptions.
