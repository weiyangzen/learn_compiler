# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textauxregister.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textauxregister.s`
Purpose: simpler custom AUX register test. Important symbols/config: `.extAuxRegister mlx/mly`, then `aex`, `lr`, `sr`. Dependencies: pseudo-op and AUX-instruction parser integration. Integration role: positive baseline for user-added AUX names. Risks/study: covers read/write operations, not just lookup.
