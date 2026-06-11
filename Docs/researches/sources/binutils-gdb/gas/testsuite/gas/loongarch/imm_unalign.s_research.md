# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_unalign.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_unalign.s`
Purpose: branch-target alignment diagnostic test. Important symbols/config: label `.L1` on a `.2byte`, later `b .L1`. Dependencies/integration: checks assembler handling of unaligned branch destinations or misaligned instruction symbols. Risks/study notes: the `.fill` is just spacing; `.L1`’s placement is the bug trigger.
