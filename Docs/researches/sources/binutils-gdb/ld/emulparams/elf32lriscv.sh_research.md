# Research: sources/binutils-gdb/ld/emulparams/elf32lriscv.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lriscv.sh`
Purpose: RV32 ILP32D default wrapper. Key config: sources RV32 defs, sets little-endian output, and on Linux uses `LIBPATH_SUFFIX="32/ilp32d 32"`. Dependencies/integration: default RV32 Linux ABI pathing. Risks/study: comment notes ABI omitted from emulation name for compatibility.
