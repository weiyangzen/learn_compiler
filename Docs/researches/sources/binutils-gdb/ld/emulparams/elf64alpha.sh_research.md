# Research: sources/binutils-gdb/ld/emulparams/elf64alpha.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64alpha.sh`
Purpose: 64-bit Alpha ELF configuration. Key config: shared/PIE generation, duplicate `.plt` behavior, `DATA_PLT` and `TEXT_PLT`, Alpha-specific NOP encoding, `.reginfo`, text start `0x120000000`. Dependencies/integration: base Alpha ELF target. Risks/study: comments note backend “magically” chooses among duplicate PLT sections.
