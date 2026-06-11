# Research: sources/binutils-gdb/ld/emulparams/elf32epiphany.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32epiphany.sh`
Purpose: Generic Epiphany ELF embedded configuration. Key config: MMR/IVT addresses, dynamic `TEXT_START_ADDR` using `___text_start`, executable symbols for heap/stack, `OTHER_SDATA_SECTIONS` alignment, `WRITABLE_RODATA`, page size 1, `NO_REL_RELOCS`. Dependencies/integration: specialized embedded script assumptions for Epiphany local memories. Risks/study: many commented alternatives indicate layout sensitivity; text start is symbol-overridable.
