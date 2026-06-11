# Research: sources/binutils-gdb/ld/emulparams/elf64_ia64_fbsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64_ia64_fbsd.sh`
Purpose: FreeBSD IA-64 wrapper. Key config: sources IA-64 base, changes text start, unsets `DATA_ADDR` and small-data ctor/dtor hacks, then sources `elf_fbsd.sh`. Dependencies/integration: FreeBSD-specific address/interpreter adjustments. Risks/study: removing `DATA_ADDR` lets template defaults take over.
