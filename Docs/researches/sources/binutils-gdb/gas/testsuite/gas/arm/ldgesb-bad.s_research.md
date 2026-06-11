# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldgesb-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldgesb-bad.s`
Purpose: negative Thumb IT/conditional alias test for `ldgesb`. Important symbols/config: `it ge` then `ldgesb`. Dependencies: legality of GE-conditional signed-byte load mnemonic in Thumb. Integration role: rejects unsupported conditional spelling. Risks/study: concise counterpart to valid `ldsgeb.s`.
