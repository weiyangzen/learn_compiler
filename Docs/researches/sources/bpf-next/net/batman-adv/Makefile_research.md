# Research: sources/bpf-next/net/batman-adv/Makefile

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/Makefile`
- Purpose: build recipe for composing the batman-adv module from feature-dependent object files.
- Important symbols/config: `obj-$(CONFIG_BATMAN_ADV) += batman-adv.o`; conditional inclusion of BATMAN_V/BLA/DAT/MCAST/DEBUG/TRACING objects; `CFLAGS_trace.o := -I$(src)`.
- Dependencies: mirrors Kconfig symbols directly.
- Integration role: concrete linkage map for the subsystem.
- Risks: compile-time composition changes behavior materially; tracing/debug support is omitted unless enabled.
- Study notes: good file for identifying the subsystem’s major modules and optional slices before reading code.
