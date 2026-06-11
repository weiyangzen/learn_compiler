# Research: sources/binutils-gdb/ld/emulparams/elf32_tic6x_linux_be.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_linux_be.sh`
Purpose: Big-endian Linux TIC6X wrapper. Key config: sources base and sets `OUTPUT_FORMAT="elf32-tic6x-linux-be"`. Dependencies/integration: thin format rename over the common TIC6X logic. Risks/study: Linux-specific behavior is mostly already in the base’s `$target` cases.
