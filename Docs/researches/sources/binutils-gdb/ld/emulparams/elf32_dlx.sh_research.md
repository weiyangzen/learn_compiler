# Research: sources/binutils-gdb/ld/emulparams/elf32_dlx.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_dlx.sh`
Purpose: DLX generic embedded ELF configuration. Key config: `SCRIPT_NAME=dlx`, generic template, `OUTPUT_FORMAT="elf32-dlx"`, zero text start, page size 1, `EMBEDDED=yes`. Dependencies/integration: minimalist generic ELF target. Risks/study: almost all policy comes from template defaults.
