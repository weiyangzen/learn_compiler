# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-target.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-target.c`
Primary multi-target live inferior with one helper thread and repeated function cycle in the main thread. Key symbols are `exit_thread`, `wait_for_gdb`, functions `function1`..`function5`, and `all_started`; comments mark breakpoints on `function1` and `function2`. Depends on pthread barriers and `sleep/alarm`. Study note: repeated loop plus named functions makes it easy to direct different inferiors/targets to different stops.
