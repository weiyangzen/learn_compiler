# Research: sources/binutils-gdb/ld/emulparams/elf32_tic6x_elf_le.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_elf_le.sh`
Purpose: Little-endian ELF-named TIC6X wrapper. Key config: sources base, sets ELF-specific little/big format names. Dependencies/integration: same backend family with alternate target names. Risks/study: format strings, not template logic, distinguish this from `elf32_tic6x_le.sh`.
