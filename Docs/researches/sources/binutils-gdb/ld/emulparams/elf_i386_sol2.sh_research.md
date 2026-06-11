# Research: sources/binutils-gdb/ld/emulparams/elf_i386_sol2.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_i386_sol2.sh`
Purpose: Solaris i386 ELF wrapper. Key config: sources `elf_i386.sh` and `solaris2.sh`, `EXTRA_EM_FILE="solaris2-x86"`, Solaris output format, interpreter `/usr/lib/ld.so.1`. Dependencies/integration: Solaris ABI symbols and loader path. Risks/study: thin but ABI-critical.
