# Research: sources/binutils-gdb/ld/testsuite/ld-mmix/x.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mmix/x.s`
Main file for linkonce/EH testcase: `_start` references weak linkonce `fn/fn2`; `fn` is in `.gnu.linkonce.t.fn`; `.gcc_except_table` references local labels inside `fn`. Role is ensuring kept/discarded linkonce functions update exception-like tables correctly. Study local-label relocations into discarded COMDATs.
