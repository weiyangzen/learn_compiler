# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event.py`
Python event listener checking pretty-printer registration timing. `new_objfile_handler` filters for the custom library basename, then verifies `objfile.pretty_printers` contains exactly one printer named `my_library`; success writes `all_good = 1` into the inferior. Depends on `gdb.events.new_objfile`. Study note: failure mode prints diagnostic printer counts/names.
