# Research: sources/binutils-gdb/ld/emulparams/elf32_tic6x_be.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_be.sh`
Purpose: Big-endian TIC6X wrapper. Key config: sources little-endian base and overrides `OUTPUT_FORMAT` to `elf32-tic6x-be`. Dependencies/integration: thin specialization. Risks/study: base file also sets `BIG_OUTPUT_FORMAT`, so this selects the default target endianness.
