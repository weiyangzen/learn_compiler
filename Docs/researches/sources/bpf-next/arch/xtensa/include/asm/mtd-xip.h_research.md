# Research: sources/bpf-next/arch/xtensa/include/asm/mtd-xip.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/mtd-xip.h`
Purpose: XIP helpers for MTD code.
Key pieces: `xip_irqpending()`, `xip_currtime()`, `xip_elapsed_since()`, `xip_cpu_idle()`.
Integration/risk/study: directly reads special registers; intended for execute-in-place timing/idle loops.
