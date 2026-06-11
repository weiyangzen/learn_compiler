# Research: sources/binutils-gdb/gas/testsuite/gas/arm/adr-invalid.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/adr-invalid.s`
Purpose: invalid `adr/adrl` symbol resolution test. Important symbols/config: references to `var` and undefined `undefinedvar`, separate `.data` definition. Dependencies: pseudo-op expansion and undefined-symbol diagnostics. Integration role: checks local defined vs undefined label handling for address pseudos. Risks/study: compare with valid `adr.s`/`adrl.s`.
