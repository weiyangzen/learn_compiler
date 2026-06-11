# Research: sources/bpf-next/arch/mips/lib/mips-atomic.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/mips-atomic.c`
Purpose: fallback interrupt-disable implementations for local IRQ save/restore on CPUs lacking `di/ei`.

Important symbols/configuration: `arch_local_irq_disable`, `arch_local_irq_save`, `arch_local_irq_restore`; inline asm manipulates CP0 status and uses `__irq_disable_hazard`.

Dependencies/integration: built only when `!CONFIG_CPU_HAS_DIEI`; exported as architecture IRQ primitives.

Risks: correctness depends on exact hazard sequencing and preemption suppression; comments note TX49 errata sensitivity.

Study notes: this file explains why simple status writes are not sufficient on older MIPS cores.
