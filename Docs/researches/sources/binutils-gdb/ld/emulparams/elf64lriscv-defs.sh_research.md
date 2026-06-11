# Research: sources/binutils-gdb/ld/emulparams/elf64lriscv-defs.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64lriscv-defs.sh`
Purpose: Shared RV64 definitions layered on RV32 defs. Key config: sources RV32 defs, sets `ELFSIZE=64` and `SEPARATE_GOTPLT=16`. Dependencies/integration: inherits most RISC-V script logic from the 32-bit base. Risks/study: layering means RV64 GP/data logic is still the RV32 implementation unless explicitly overridden.
