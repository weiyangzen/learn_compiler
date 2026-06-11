# Research: sources/binutils-gdb/gas/testsuite/gas/arc/ld2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/ld2.s`
Purpose: broader `ld`/`lr` addressing coverage. Important symbols/config: plain loads, symbol memory operand `[foo]`, absolute `[900]`, negative offsets, and auxiliary register load `lr r0,[status]`. Dependencies: normal memory and AUX-register addressing parsers. Integration role: validates both memory and `lr` instruction syntaxes in one file. Risks/study: `status` names the AUX-register alias path.
