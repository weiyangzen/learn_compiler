# Research: sources/binutils-gdb/ld/emulparams/elf32epiphany_4x4.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32epiphany_4x4.sh`
Purpose: Epiphany 4x4 specific configuration. Key config: custom script name and extra emulation, stripped-out generic section symbols, `TEXT_START_ADDR=0x40`, `NOP=0x01a2`, `NO_SMALL_DATA=yes`, IVT settings, `MAXPAGESIZE=1`. Dependencies/integration: board-specific variant. Risks/study: file retains many commented experiments, indicating fragile layout constraints.
