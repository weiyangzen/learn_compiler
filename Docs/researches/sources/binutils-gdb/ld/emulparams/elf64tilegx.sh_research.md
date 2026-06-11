# Research: sources/binutils-gdb/ld/emulparams/elf64tilegx.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64tilegx.sh`
Purpose: 64-bit TILE-Gx ELF configuration. Key config: shared/PIE/combreloc, 64-byte alignment, `SEPARATE_GOTPLT=16`, fixed interrupt vectors in high canonical address space. Dependencies/integration: 64-bit counterpart to TILE-Gx 32-bit config. Risks/study: interrupt vector VMAs are sign-extended 64-bit constants.
