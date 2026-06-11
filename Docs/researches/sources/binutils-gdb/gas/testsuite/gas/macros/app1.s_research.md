# Research: sources/binutils-gdb/gas/testsuite/gas/macros/app1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/app1.s`
Tests `#APP` preprocessing mode interaction with macros when the file starts in `#NO_APP` and never returns. Macro `foo` emits `label_a`; raw APP-mode lines define `label_b`. Study note: this isolates CPP/app-mode transitions around macro invocation.
