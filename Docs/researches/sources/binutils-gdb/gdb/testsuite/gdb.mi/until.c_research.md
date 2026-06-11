# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/until.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/until.c`
Structured control-flow program for `until` command/MI tests. `foo` contains a small loop and several commented landmark lines (`in-loop`, `after-loop`, `until-here`, `until-there`), while `main` adds an `at-return` marker. No dependencies. Risk/study: line-sensitive tests become brittle if formatting changes.
