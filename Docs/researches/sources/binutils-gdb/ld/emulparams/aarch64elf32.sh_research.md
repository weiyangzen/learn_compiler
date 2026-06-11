# Research: sources/binutils-gdb/ld/emulparams/aarch64elf32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64elf32.sh`
Purpose: ILP32 AArch64 bare-metal variant. Key config: `ARCH="aarch64:ilp32"`, `ELFSIZE=32`, 32-bit AArch64 output formats, smaller `SEPARATE_GOTPLT=12`, otherwise inherits the same embedded ELF structure as the 64-bit base. Dependencies/integration: also sources `dt-relr.sh`; reuses `EXTRA_EM_FILE=aarch64elf`. Risks/study: unusual ABI combination; any code assuming AArch64 implies 64-bit ELF would be wrong here.
