# Research: sources/bpf-next/arch/sh/include/mach-x3proto/mach/ilsel.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-x3proto/mach/ilsel.h`
Interrupt-level select API for X3Proto. `ilsel_source_t` names routeable sources and aliasing cases, while `ilsel_enable()`, `ilsel_enable_fixed()`, and `ilsel_disable()` provide the runtime control surface; the alias enum values show that IRQ-level tables are interleaved and nontrivial.
