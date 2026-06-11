# Research: sources/binutils-gdb/ld/emulparams/elf64_ia64.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64_ia64.sh`
Purpose: Main IA-64 ELF configuration. Key config: huge text/data base addresses, shared/PIE generation, bundle NOP, conditional PIE `.opd` placement and `.rela.opd`, unwind sections, and small-data ctor/dtor quirks for old Intel C++. Dependencies/integration: base for FreeBSD/VMS derivatives. Risks/study: comments document relaxation interference with `COMMONPAGESIZE`; `.opd` placement is PIE-sensitive.
