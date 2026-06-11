# Research: sources/binutils-gdb/ld/emulparams/elf64kvx.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64kvx.sh`
Purpose: 64-bit KVX ELF embedded configuration. Key config: `ARCH=kvx`, bundle-NOP, 64-bit ELF, `NO_REL_RELOCS=yes`, `EXTRA_EM_FILE=kvxelf`, `EMBEDDED=yes`, no small data, shared-script generation. Dependencies/integration: embedded 64-bit KVX target. Risks/study: very similar to 32-bit KVX with ELFSIZE/embeddedness differences.
