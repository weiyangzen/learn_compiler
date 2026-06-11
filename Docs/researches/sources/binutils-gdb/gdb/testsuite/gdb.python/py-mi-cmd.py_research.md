# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-cmd.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-cmd.py`
MI-command API exerciser. `pycmd1`, `pycmd2`, `pycmd3`, `no_invoke`, `free_invoke`, `run_exception_tests`, and `run_execute_mi_tests` cover many return shapes, invalid keys, redefinition/redirection, missing `invoke`, and `gdb.execute_mi` round-tripping. Risks/study notes: MI serialization constraints are the point, including denatured exceptions and acceptance/rejection of dict keys.
