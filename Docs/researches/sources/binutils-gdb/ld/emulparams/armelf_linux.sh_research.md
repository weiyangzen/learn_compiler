# Research: sources/binutils-gdb/ld/emulparams/armelf_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf_linux.sh`
Purpose: Linux ARM baseline. Key config: ARM ELF with shared/PIE generation, `TARGET2_TYPE=got-rel`, Linux userland `TEXT_START_ADDR=0x10000`, data/bss symbols, no small data. Dependencies/integration: base for Linux EABI/FDPIC and big-endian wrappers. Risks/study: lacks explicit exception-table sections; those are added by EABI wrapper.
