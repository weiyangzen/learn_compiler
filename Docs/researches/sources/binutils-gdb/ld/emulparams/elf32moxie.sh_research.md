# Research: sources/binutils-gdb/ld/emulparams/elf32moxie.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32moxie.sh`
Purpose: Big-endian Moxie ELF embedded configuration. Key config: big/little format strings, text start `0x1000`, page size constant, `ARCH=moxie`, `EMBEDDED=yes`, `STACK_ADDR=0x400000`. Dependencies/integration: simple target definition. Risks/study: default output is big-endian here.
