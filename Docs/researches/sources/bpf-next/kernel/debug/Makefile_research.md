# Research: sources/bpf-next/kernel/debug/Makefile

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/Makefile`
Purpose: build wiring for the kernel debugger core.

Important symbols/configuration:
- `obj-$(CONFIG_KGDB)` builds `debug_core.o` and `gdbstub.o`.
- `obj-$(CONFIG_KGDB_KDB)` adds the `kdb/` subdirectory.

Dependencies/integration:
- The file is the switchboard between the generic KGDB core and the optional KDB shell.

Risks:
- Minimal; behavior is entirely Kconfig-driven.

Study notes:
- This Makefile shows the layering: KGDB base first, KDB as an optional frontend.
