# Research: sources/binutils-gdb/ld/emulparams/elf64ppc_fbsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64ppc_fbsd.sh`
Purpose: FreeBSD PPC64 wrapper. Key config: sources `elf64ppc.sh` and `elf_fbsd.sh`, sets FreeBSD output and `DEFAULT_PLT_STATIC_CHAIN=1`. Dependencies/integration: FreeBSD ABI tweak over PPC64 base. Risks/study: same static-chain note as LE FreeBSD PPC64.
