# Research: sources/binutils-gdb/ld/emulparams/elf32lriscv_ilp32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lriscv_ilp32.sh`
Purpose: RV32 ILP32 wrapper. Key config: same as base RV32 wrapper but Linux libpath suffix is `32/ilp32 32`. Dependencies/integration: ABI-specific library search policy. Risks/study: only libpath policy differs from ILP32D wrapper in this file.
