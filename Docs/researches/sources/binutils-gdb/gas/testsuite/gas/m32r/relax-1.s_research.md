# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/relax-1.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/relax-1.s`
Purpose: branch relaxation test across sections with non-zero offsets. Important symbols/config: `.section .branch` label `branch:` with `bra Work`, and `.text` labels `DoesNotWork`/`Work`. Dependencies/integration: validates relaxation into a different segment target. Risks/study notes: layout and section choice are deliberate.
