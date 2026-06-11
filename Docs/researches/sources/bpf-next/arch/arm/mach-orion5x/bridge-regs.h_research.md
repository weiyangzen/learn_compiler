# Research: sources/bpf-next/arch/arm/mach-orion5x/bridge-regs.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/bridge-regs.h`
Purpose: address macros for Orion CPU bridge/timer/IRQ/reset registers. Integration role: shared low-level register map consumed by common, IRQ, timer, power-off, and watchdog code. Risks/study: pure ABI header; offsets must match silicon exactly.
