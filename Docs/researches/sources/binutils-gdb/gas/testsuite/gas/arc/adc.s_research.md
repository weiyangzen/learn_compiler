# Research: sources/binutils-gdb/gas/testsuite/gas/arc/adc.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/adc.s`
Purpose: ARC operand/suffix coverage for `adc`. Important symbols/config: register aliases, small/large immediates, symbol operand `foo`, condition-code suffixes, and flag-setting `.f`. Dependencies: ARC encoder for 3-operand arithmetic, immediate range selection, and conditional/flag suffix parsing. Integration role: broad positive matrix for one opcode family. Risks/study: includes out-of-range literals too, likely to force limm encodings rather than errors; compare with explicit `*-err.s` files for true negatives.
