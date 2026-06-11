# Research: sources/binutils-gdb/ld/emulparams/aarch64haiku.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64haiku.sh`
Purpose: Haiku AArch64 linker parameters. Key config: same general AArch64 ELF userland setup plus `source_sh .../elf_haiku.sh`, which supplies Haiku’s runtime loader path. Dependencies/integration: combines AArch64 defaults with shared Haiku ELF interpreter settings. Risks/study: the final interpreter name is inherited indirectly, so behavior is split across files.
