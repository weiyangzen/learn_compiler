# Research: sources/binutils-gdb/ld/emulparams/elf32briscv.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32briscv.sh`
Purpose: Big-endian RV32 wrapper. Key config: sources little-endian RV32 defs and overrides `OUTPUT_FORMAT` to `elf32-bigriscv`. Dependencies/integration: endian-only specialization. Risks/study: other ABI defaults come entirely from the little-endian base.
