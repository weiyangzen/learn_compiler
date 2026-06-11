# Research: sources/bpf-next/arch/arm/mach-dove/bridge-regs.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/bridge-regs.h`
- Purpose and role: register map for the Dove MBus-L to MBus bridge, IRQ block, reset, and timer base.
- Key symbols/config: `CPU_CONTROL`, `RSTOUTn_MASK`, `SYSTEM_SOFT_RESET`, IRQ mask/cause offsets, `POWER_MANAGEMENT`, `TIMER_*`.
- Dependencies, risks, study notes: heavily used by `common.c`, `irq.c`, and reset/watchdog paths. This file is the MMIO contract for several subsystems.
