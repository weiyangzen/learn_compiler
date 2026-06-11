# Research: sources/binutils-gdb/ld/emulparams/shelf_nto.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/shelf_nto.sh`
Purpose: SH QNX ELF configuration. Key config: text start `0x08040000`, shared scripts, `_btext` symbol for shared links, entry `_start`. Dependencies/integration: QNX variant without embedded assumptions. Risks/study: standalone rather than wrapper over `shelf.sh`.
