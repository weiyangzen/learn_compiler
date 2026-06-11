# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-ldff1-invalid.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-ldff1-invalid.s`
Purpose: focused regression test for PR22988-style misparsing of `ldff1*` addressing forms. Important symbols are the deliberately invalid vector-base forms like `[z1.d]` and ambiguous scalar forms like `[x1, x1]`, which comments say were previously accepted as other encodings. Integration role: ensures GAS rejects illegal first-fault load syntaxes instead of silently canonicalizing them. Risk: exactly the kind of bug that produces wrong machine code while looking superficially valid.
