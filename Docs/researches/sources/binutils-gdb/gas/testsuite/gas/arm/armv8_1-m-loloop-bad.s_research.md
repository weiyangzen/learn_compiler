# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-loloop-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-loloop-bad.s`
Purpose: negative low-overhead loop instruction test. Important symbols/config: `wls`, bad `dls lr,pc`, invalid `le` operands and out-of-range immediates. Dependencies: low-overhead loop validator. Integration role: rejects malformed loop setup/ending forms. Risks/study: comments absent but bad operands are obvious.
