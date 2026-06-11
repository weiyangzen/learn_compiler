# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpcxt-reg.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpcxt-reg.s`
Purpose: FPCXT register alias coverage across multiple syntaxes. Important symbols/config: `vstr/vldr`, `vmrs/vmsr` with `FPCXTNS/FPCXTS` and `_NS/_S` spellings in mixed case. Dependencies: special VFP context register namespace tables. Integration role: validates alias normalization across transfer instructions. Risks/study: naming coverage dominates.
