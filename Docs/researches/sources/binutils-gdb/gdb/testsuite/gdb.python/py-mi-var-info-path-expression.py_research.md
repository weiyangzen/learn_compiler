# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-var-info-path-expression.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-var-info-path-expression.py`
Pretty printer for `struct cons *` values. `cons_pp` uses `to_string` and `children` to expose either `nil`, atom, or `car`/`cdr`, and it trims `gdb.pretty_printers` before appending its lookup; study note is that child naming directly shapes MI path expressions.
