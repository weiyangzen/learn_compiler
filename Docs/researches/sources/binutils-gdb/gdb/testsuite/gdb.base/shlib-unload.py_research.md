# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.py

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.py`
Purpose: GDB Python helper that records breakpoint modification events. It imports `gdb`, maintains `bp_modified_counts`, defines `bp_modified(bp)` to count by breakpoint number, and connects it to `gdb.events.breakpoint_modified`. Study note: useful for verifying that unload-related breakpoint relinking produces the expected event stream.
