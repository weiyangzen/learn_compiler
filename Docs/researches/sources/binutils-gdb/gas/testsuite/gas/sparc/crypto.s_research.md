# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/crypto.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/crypto.s`
Purpose: positive coverage for SPARC crypto extension instructions. Important symbols/config: hash op mnemonics, AES/DES/Kasumi/Camellia forms, CRC, and full `mpmul/montmul/montsqr` immediate space 0..31. Dependencies/integration: opcode table coverage for v9e/v9m-era crypto and matrix-math instructions. Risks/study notes: immediate-range completeness is the important part for the `*mul/*sqr` families.
