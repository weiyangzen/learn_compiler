# Research: sources/binutils-gdb/ld/emulparams/elf32or1k_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32or1k_linux.sh`
Purpose: Linux OR1K wrapper. Key config: sources base, unsets embedded, enables shared/PIE/combreloc generation, and moves text start to `0x2000`. Dependencies/integration: userland conversion of OR1K baseline. Risks/study: thin but meaningful mode switch.
