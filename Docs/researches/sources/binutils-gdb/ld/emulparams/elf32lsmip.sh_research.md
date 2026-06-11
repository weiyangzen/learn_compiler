# Research: sources/binutils-gdb/ld/emulparams/elf32lsmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lsmip.sh`
Purpose: Little-endian MIPS wrapper with explicit entry. Key config: sources `elf32lmip.sh`, sets `ENTRY=__start`. Dependencies/integration: LE analog of `elf32bsmip.sh`. Risks/study: very small but entry symbol matters.
