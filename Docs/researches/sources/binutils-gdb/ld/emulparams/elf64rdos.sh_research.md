# Research: sources/binutils-gdb/ld/emulparams/elf64rdos.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64rdos.sh`
Purpose: RDOS x86-64 ELF configuration. Key config: sources `plt_unwind`, 64-bit x86-64 ELF, fixed max/common page size 0x1000, unusual high text and large-data addresses, shared/PIE generation, large sections, native detection. Dependencies/integration: x86-64 backend with RDOS address-space policy. Risks/study: address choices are highly platform-specific and unlike Linux.
