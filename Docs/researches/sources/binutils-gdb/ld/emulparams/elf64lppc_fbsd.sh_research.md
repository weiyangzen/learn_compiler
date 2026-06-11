# Research: sources/binutils-gdb/ld/emulparams/elf64lppc_fbsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64lppc_fbsd.sh`
Purpose: FreeBSD little-endian PPC64 wrapper. Key config: sources `elf64lppc.sh` and `elf_fbsd.sh`, sets FreeBSD format and `DEFAULT_PLT_STATIC_CHAIN=1`. Dependencies/integration: FreeBSD-specific PPC64 LE ABI tweak. Risks/study: `DEFAULT_PLT_STATIC_CHAIN` is a notable platform policy change.
