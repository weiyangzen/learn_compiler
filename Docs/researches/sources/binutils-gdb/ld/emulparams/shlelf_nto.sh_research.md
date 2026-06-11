# Research: sources/binutils-gdb/ld/emulparams/shlelf_nto.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/shlelf_nto.sh`
Purpose: Little-endian SH QNX ELF configuration. Key config: same as `shelf_nto.sh` but LE output `elf32-shl`. Dependencies/integration: standalone LE QNX variant. Risks/study: duplicates the BE file instead of sourcing it.
