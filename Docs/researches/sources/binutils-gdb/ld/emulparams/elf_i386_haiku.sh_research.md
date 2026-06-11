# Research: sources/binutils-gdb/ld/emulparams/elf_i386_haiku.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_i386_haiku.sh`
Purpose: Haiku i386 ELF wrapper. Key config: sources `elf_i386.sh` and `elf_haiku.sh`, sets text/nonpaged text start `0x200000`, `MAXPAGESIZE=0x1000`, `NOP=0x90909090`, output format unchanged. Dependencies/integration: Haiku userland adjustments. Risks/study: explicit NOP pattern set here, not in base.
