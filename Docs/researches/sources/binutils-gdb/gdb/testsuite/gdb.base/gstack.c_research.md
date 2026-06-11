# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gstack.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gstack.c`
Runs forever after writing `"looping\n"` directly with `write(1, ...)`. Integration role is giving `gstack`/attach tests a live process with observable startup; risk is intentional infinite loop.
