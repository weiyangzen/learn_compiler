# Research: sources/binutils-gdb/ld/emulparams/elf32mt.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32mt.sh`
Purpose: MT embedded ELF configuration. Key config: generic template, `OUTPUT_FORMAT="elf32-mt"`, `ENTRY=_start`, stack symbol/sentinel, shared-library stack suppression, `ELFSIZE=32`. Dependencies/integration: straightforward embedded target. Risks/study: stack default is expression-based and disabled for shared links.
