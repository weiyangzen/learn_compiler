# Research: sources/binutils-gdb/ld/emulparams/elf32lriscv-defs.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lriscv-defs.sh`
Purpose: Shared RV32 ELF definitions. Key config: `ARCH=riscv`, `NO_REL_RELOCS=yes`, shared/PIE enabled except `riscv*-elf`, page sizes, `__DATA_BEGIN__`, `__SDATA_BEGIN__`, `.interp`, computed `__global_pointer$`, `DATA_GOT=" "`, `SEPARATE_GOTPLT=8`. Dependencies/integration: base for multiple RV32 ABI/endian variants. Risks/study: the GP calculation is carefully designed to maximize small-data reach while avoiding rodata relaxation issues.
