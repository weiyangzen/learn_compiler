# Research: sources/binutils-gdb/gas/testsuite/gas/z80/offset.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/offset.s`
Purpose: offset/displacement syntax and relative-branch coverage. Important symbols: labels `10`, `1`, `2`, `3`; `ix/iy` displacements including `-128` and `+127`, `djnz`, multiple `jr` variants, and `.balign 0x80`. Dependencies/integration: checks signed displacement limits and label arithmetic. Risks/study: useful edge-case file for index displacement encoding.
