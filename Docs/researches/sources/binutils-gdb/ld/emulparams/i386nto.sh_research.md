# Research: sources/binutils-gdb/ld/emulparams/i386nto.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/i386nto.sh`
Purpose: QNX Neutrino i386 ELF configuration. Key config: text start `0x08048000`, `_btext` symbol for shared links, x86 ELF backend, shared-script generation, NOP `0x9090`. Dependencies/integration: QNX i386 userland. Risks/study: no PIE generation shown here.
