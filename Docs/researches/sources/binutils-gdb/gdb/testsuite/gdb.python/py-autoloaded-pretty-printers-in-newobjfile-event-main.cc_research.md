# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event-main.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event-main.cc`
Main executable for the new-objfile pretty-printer timing test. Global `bool all_good = false` is updated from Python, and `main` constructs `MyClassTestLib test(1)` then returns at a marked inspection point. Depends on the library header and external Python event script. Study note: `all_good` is the C-visible assertion channel from Python to the harness.
