# Research: sources/binutils-gdb/gas/testsuite/gas/arc/lpcount-err.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/lpcount-err.s`
Purpose: negative test for `LP_COUNT` restrictions. Important symbols/config: `.cpu HS`, `mpy/ld/div` using `lp_count` as destination with expected errors. Dependencies: special-register hazard rules for multi-cycle ops. Integration role: ensures assembler rejects architecturally forbidden destinations. Risks/study: diagnostics are semantic, not syntax-only.
