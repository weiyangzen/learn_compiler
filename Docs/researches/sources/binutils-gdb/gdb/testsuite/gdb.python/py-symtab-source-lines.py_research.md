# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-symtab-source-lines.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-symtab-source-lines.py`
Adds commands `py-list` and `py-list-unstyled` that use `gdb.current_progspace().find_pc_line(pc).symtab.source_lines(...)`. It exercises ranged retrieval, missing-file handling, and styled vs unstyled line rendering via `gdb.Style("line-number")`.
