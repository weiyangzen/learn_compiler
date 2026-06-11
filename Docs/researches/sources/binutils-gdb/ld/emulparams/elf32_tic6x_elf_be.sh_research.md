# Research: sources/binutils-gdb/ld/emulparams/elf32_tic6x_elf_be.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_elf_be.sh`
Purpose: Big-endian ELF-named TIC6X wrapper. Key config: sources base and sets `OUTPUT_FORMAT="elf32-tic6x-elf-be"`. Dependencies/integration: distinct BFD format naming for ELF-specific variant. Risks/study: small string differences can select different backends.
