# Research: sources/binutils-gdb/gas/testsuite/gas/arm/inst-po-2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/inst-po-2.s`
Purpose: `.inst/.inst.w/.inst.n` directive edge cases. Important symbols/config: `.inst .L1`, ARM/Thumb mode switches, wide/narrow raw encodings, `1<<31`. Dependencies: raw-instruction directive parsing of expressions and width qualifiers. Integration role: ensures `.inst*` works with labels and large constants. Risks/study: mixed ARM/Thumb widths are the main point.
