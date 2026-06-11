# Research: sources/binutils-gdb/ld/emulparams/elf32iq10.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32iq10.sh`
Purpose: IQ2000 embedded ELF configuration. Key config: generic template, text at `0x80000000`, data at `0x1000`, `_start`, embedded mode, stack symbol. Dependencies/integration: simple memory map. Risks/study: mostly identical to `elf32iq2000.sh` but with fewer ctor/dtor symbols.
