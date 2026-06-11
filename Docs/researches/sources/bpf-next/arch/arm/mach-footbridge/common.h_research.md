# Research: sources/bpf-next/arch/arm/mach-footbridge/common.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/common.h`
- Purpose: small shared header exposing FootBridge init/restart/timer helpers across board files.
- Important symbols: prototypes for `footbridge_map_io`, `footbridge_init_irq`, timer init routines, ISA IRQ init, restart, and sched clock setup.
- Dependencies/integration/risk: mostly declaration glue; keep prototypes aligned with per-board machine descriptors and timer selection.
