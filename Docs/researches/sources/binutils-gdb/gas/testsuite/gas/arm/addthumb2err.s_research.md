# Research: sources/binutils-gdb/gas/testsuite/gas/arm/addthumb2err.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/addthumb2err.s`
Purpose: negative Thumb-2 operand restrictions for `add/sub` with SP and shifted register. Important symbols/config: many `add/adds/sub/subs sp,sp,r0,<shift>` forms. Dependencies: Thumb-2 decoder constraints for SP-special forms. Integration role: ensures assembler rejects unsupported shift modes/operand combinations. Risks/study: exhaustive by shift kind, including `RRX`.
