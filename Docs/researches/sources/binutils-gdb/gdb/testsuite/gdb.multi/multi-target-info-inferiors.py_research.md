# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-target-info-inferiors.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-target-info-inferiors.py`
Python helper implementing `info connections`/`info inferiors` style output using the GDB Python API. Important symbols are `conn_num`, `make_target_connection_string`, `info_connections`, and `info_inferiors`, with careful column-width formatting and use of `gdb.connections()`, `selected_inferior()`, and `inferiors()`. Depends on the in-process `gdb` module. Integration role is validating API parity with GDB’s built-in reporting.
