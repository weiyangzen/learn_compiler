# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-bad-entry-addr-lib.s

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-bad-entry-addr-lib.s`
Purpose: hand-written assembly DSO crafted to expose a bad-entry-address bug. It defines `lib_var` in `.rodata` and a dummy executable `.not_text` section solely to force an extra LOAD segment, affecting how GDB derives text section indices. Risk/study note: segment layout, not executable behavior, is the essence here.
