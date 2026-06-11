# Research: sources/bpf-next/arch/powerpc/mm/ptdump/Makefile

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/Makefile`
Build rules for page-table dump support. It always builds `ptdump.o`, selects platform-specific decoders (`shared.o`, `8xx.o`, `book3s64.o`), and conditionally adds debugfs helpers for BATs, segment registers, and hash page tables under `CONFIG_PTDUMP_DEBUGFS`.

This file integrates the ptdump subsystem into architecture builds and shows which debug views are architecture-dependent versus common.
