# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-loloop.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-loloop.s`
Purpose: positive low-overhead loop coverage. Important symbols/config: label `.Lstart`, `wls`, `dls`, `le` with labels and negative immediates. Dependencies: Armv8.1-M low-overhead loop encodings. Integration role: acceptance baseline for loop instructions. Risks/study: label/immediate `le` forms are both exercised.
