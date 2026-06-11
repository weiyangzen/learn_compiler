# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/ibt-plt-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/ibt-plt-1.s`
Purpose: function `foo` calls `bar2@PLT` and jumps to `bar1@PLT`, plus a `.note.gnu.property` advertising CET/IBT-compatible property value `0x1`. Integration role is PLT generation under IBT-enabled GNU property notes. Study note: the property block, not the body, is the main test input.
