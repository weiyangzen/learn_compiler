# Research: sources/binutils-gdb/ld/emulparams/score3_elf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/score3_elf.sh`
Purpose: SCORE3 ELF configuration. Key config: big-endian default, `GROUP` libraries, text/nonpaged/shared text starts, `_gp` computation, bss/data/sdata symbols, simulator stack, shared-script generation. Dependencies/integration: score ELF backend with typical MIPS-like GP handling. Risks/study: library group default is unusual among emulparams files.
