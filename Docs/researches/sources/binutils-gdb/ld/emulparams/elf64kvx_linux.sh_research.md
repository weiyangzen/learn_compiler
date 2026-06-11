# Research: sources/binutils-gdb/ld/emulparams/elf64kvx_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64kvx_linux.sh`
Purpose: 64-bit KVX Linux ELF configuration. Key config: same base layout as KVX64 but no `EMBEDDED=yes`, enables PIE generation, text starts at first user page `0x10000`. Dependencies/integration: Linux userland counterpart. Risks/study: embedded-mode omission is the main behavioral change.
