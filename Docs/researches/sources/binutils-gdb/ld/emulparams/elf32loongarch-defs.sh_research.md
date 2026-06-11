# Research: sources/binutils-gdb/ld/emulparams/elf32loongarch-defs.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32loongarch-defs.sh`
Purpose: Shared 32-bit LoongArch ELF definitions. Key config: `ARCH=loongarch`, `NO_REL_RELOCS=yes`, `EXTRA_EM_FILE=loongarchelf`, `ELFSIZE=32`, native detection, shared/PIE enabled except `*-elf`, page sizes, `SEPARATE_GOTPLT=0`, and `.interp` injection. Dependencies/integration: base for LoongArch32 variants. Risks/study: shared-library support is target-pattern controlled here.
