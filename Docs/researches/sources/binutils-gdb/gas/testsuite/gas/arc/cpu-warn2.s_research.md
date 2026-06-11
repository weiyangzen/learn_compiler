# Research: sources/binutils-gdb/gas/testsuite/gas/arc/cpu-warn2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-warn2.s`
Purpose: multiple `.cpu` directive rejection. Important symbols/config: `.cpu EM` then `.cpu HS` with expected error. Dependencies: single-CPU-directive state tracking. Integration role: catches accidental target redefinition in one file. Risks/study: clean syntax-level policy test.
