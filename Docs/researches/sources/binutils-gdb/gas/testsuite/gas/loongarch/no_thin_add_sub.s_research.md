# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/no_thin_add_sub.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/no_thin_add_sub.s`
Purpose: relocation-thinning behavior test for add/sub pairs across sections without relaxation assumptions. Important symbols/config: multiple sections and label differences emitted via `.4byte` and `.8byte`. Dependencies/integration: checks when GAS/BFD emits real add/sub reloc pairs versus resolving locally. Risks/study notes: comments mark intended relocation categories; section boundaries are the important variable.
