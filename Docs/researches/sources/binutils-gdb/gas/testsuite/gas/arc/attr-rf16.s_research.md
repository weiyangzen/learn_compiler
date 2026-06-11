# Research: sources/binutils-gdb/gas/testsuite/gas/arc/attr-rf16.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-rf16.s`
Purpose: attribute affects register-set legality. Important symbols/config: `.arc_attribute Tag_ARC_ABI_rf16,1` with `mov r8,0` and `mov r16,0`. Dependencies: ABI RF16 handling and register-range validation. Integration role: checks emitted ABI attribute and instruction acceptance/rejection interplay. Risks/study: whether `r16` is allowed is the key edge.
