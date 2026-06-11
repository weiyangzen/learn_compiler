# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-registration.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-registration.py`
Defines two printer collections with the same collection name (`"pp-test"`) but different output classes (`pp_s1` vs `pp_s2`), plus a function-based printer. It is explicitly about `register_pretty_printer(..., replace=...)` behavior rather than printer complexity.
