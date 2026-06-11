# Research: sources/binutils-gdb/ld/emulparams/elf32or1k.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32or1k.sh`
Purpose: OpenRISC 1000 embedded ELF baseline. Key config: page sizes, vectors section, `NO_REL_RELOCS=yes`, `COMMONPAGESIZE`, `NOP`, `EMBEDDED=yes`. Dependencies/integration: base for Linux wrapper. Risks/study: `.vectors` is forced into readonly startup area.
