# Research: sources/bpf-next/arch/mips/loongson64/smp.h

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/smp.h`
Purpose: shared constants for Loongson-3 SMP mailbox/IPI MMIO layout. It defines `smp_group[]` bases, per-core offsets, and register offsets like `STATUS0`, `SET0`, `CLEAR0`, and `BUF`. Integration role is purely structural but heavily used by `smp.c`.
