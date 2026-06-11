# Research: sources/binutils-gdb/ld/emulparams/elf32_sparc_sol2.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_sparc_sol2.sh`
Purpose: Solaris 2 SPARC ELF variant. Key config: sources SPARC base and `solaris2.sh`, sets `EXTRA_EM_FILE=solaris2`, Solaris-specific output format and interpreter `/usr/lib/ld.so.1`. Dependencies/integration: combines generic SPARC ELF with Solaris ABI symbols and PIE support from shared fragment. Risks/study: Solaris local-symbol requirements come indirectly from `solaris2.sh`.
