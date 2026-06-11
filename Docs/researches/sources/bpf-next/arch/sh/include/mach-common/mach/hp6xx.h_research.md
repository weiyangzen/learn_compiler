# Research: sources/bpf-next/arch/sh/include/mach-common/mach/hp6xx.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/hp6xx.h`
HP Jornada/Palmtop board constants: event-to-IRQ mappings, DAC channels, GPIO bit meanings, touch-screen scan constants, and a couple raw port addresses. It depends on `sh_intc`, `hd64461`, and raw I/O helpers; integration is board support and drivers toggling these bits, with risk around magic values and mixed legacy controllers.
