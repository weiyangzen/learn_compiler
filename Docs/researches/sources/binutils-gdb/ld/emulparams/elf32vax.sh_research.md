# Research: sources/binutils-gdb/ld/emulparams/elf32vax.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32vax.sh`
Purpose: VAX ELF configuration. Key config: text start `0x10000` or `0x1000` for `-n/-N`, page size constant, shared-script generation, `NO_SMALL_DATA=yes`, `NOP=0x0101`. Dependencies/integration: simple VAX ELF userland target. Risks/study: `LD_FLAG` directly influences text start.
