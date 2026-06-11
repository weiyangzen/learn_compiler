# Research: sources/binutils-gdb/gas/testsuite/gas/macros/nesting1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/nesting1.s`
Nested macro-definition test where `func1` defines another macro `data1` and invokes helper macro `entry`; token pasting through `\()\t` selects `.dc.<t>`. It depends on nested macro scope and delayed substitution. Risk is parser state around inner macro definitions.
