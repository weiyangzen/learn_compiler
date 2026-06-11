# Research: sources/binutils-gdb/ld/emulparams/elf_s390.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_s390.sh`
Purpose: 31-bit s390 ELF configuration. Key config: shared/PIE generation, no small data, `IREL_IN_PLT`, `SYMBOL_ABI_ALIGNMENT=2`, text start `0x00400000`. Dependencies/integration: 32-bit s390 counterpart to `elf64_s390.sh` but without extra fragments. Risks/study: no RELRO-script generation is enabled here.
