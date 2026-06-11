# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textinsn-errors.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn-errors.s`
Purpose: invalid `.extInstruction` definition smoke test. Important symbols/config: one custom instruction with `SUFFIX_FLAG|SUFFIX_COND`, `SYNTAX_2OP`. Dependencies: pseudo-op validation for encoding/syntax combinations. Integration role: ensures bad extension declarations fail early. Risks/study: exact invalidity is not annotated here; companion stderr baseline would clarify.
