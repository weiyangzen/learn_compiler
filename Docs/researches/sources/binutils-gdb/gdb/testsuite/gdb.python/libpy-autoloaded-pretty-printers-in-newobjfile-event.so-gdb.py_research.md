# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/libpy-autoloaded-pretty-printers-in-newobjfile-event.so-gdb.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/libpy-autoloaded-pretty-printers-in-newobjfile-event.so-gdb.py`
Auto-loaded pretty-printer registration script for a shared library. It defines `MyClassTestLibPrinter`, `build_pretty_printer()`, and registers a `RegexpCollectionPrettyPrinter` on `gdb.current_objfile()`. Depends on `gdb.printing`. Study focus is whether pretty-printers are registered before `new_objfile` Python listeners run.
