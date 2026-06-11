# Research: sources/binutils-gdb/ld/emulparams/elf64loongarch-defs.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64loongarch-defs.sh`
Purpose: Shared 64-bit LoongArch ELF definitions. Key config: `ARCH=loongarch`, `ELFSIZE=64`, native detection, shared/PIE for non-`*-elf`, fixed LoongArch NOP, text/page sizes, `DATA_GOT=" "`, `SEPARATE_GOTPLT=16`, `.interp` injection. Dependencies/integration: base for LoongArch64. Risks/study: comments note NOP is always encoded big-endian numerically.
