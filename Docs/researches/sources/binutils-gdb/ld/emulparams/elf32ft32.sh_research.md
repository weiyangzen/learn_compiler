# Research: sources/binutils-gdb/ld/emulparams/elf32ft32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ft32.sh`
Purpose: FT32 generic embedded ELF configuration. Key config: `SCRIPT_NAME=ft32`, generic template, `OUTPUT_FORMAT="elf32-ft32"`, zero text start, max page size constant, `ARCH=ft32`, `EMBEDDED=yes`. Dependencies/integration: minimal target descriptor. Risks/study: almost all semantics come from generic ELF script.
