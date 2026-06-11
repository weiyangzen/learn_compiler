# Research: sources/binutils-gdb/ld/emulparams/elf_x86_64_haiku.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_x86_64_haiku.sh`
Purpose: Haiku x86-64 wrapper. Key config: sources x86-64 base and `elf_haiku.sh`, sets `EXTRA_EM_FILE="elf-x86-64"`. Dependencies/integration: Haiku runtime loader path plus x86-64 base. Risks/study: no address overrides here.
