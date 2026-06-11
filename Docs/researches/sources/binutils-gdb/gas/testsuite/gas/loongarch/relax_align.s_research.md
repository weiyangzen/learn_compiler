# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/relax_align.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/relax_align.s`
Purpose: max-skip boundary test for `.align` under relaxation. Important symbols/config: `.align 4` with omitted max, exact values `0`, `1`, `11`, `12`, `0xffffffff`, then out-of-range negatives. Dependencies/integration: validates accepted maximum-skip range and ignore behavior for invalid values. Risks/study notes: comments describe expected ignore semantics.
