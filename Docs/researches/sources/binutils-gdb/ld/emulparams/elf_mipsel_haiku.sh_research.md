# Research: sources/binutils-gdb/ld/emulparams/elf_mipsel_haiku.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_mipsel_haiku.sh`
Purpose: Haiku MIPS little-endian wrapper. Key config: sources `elf32lmip.sh` and `elf_haiku.sh`. Dependencies/integration: adds Haiku interpreter path to LE MIPS base. Risks/study: no direct output override beyond the sourced LE base.
