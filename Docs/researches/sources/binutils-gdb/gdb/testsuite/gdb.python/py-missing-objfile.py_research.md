# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile.py`
Missing-objfile handler harness using `gdb.missing_objfile.MissingObjfileHandler`. It validates argument types, records last build-id/filename, supports handler return modes, copies `.dwp` sidecars when present, and logs handler invocation order. Study notes: this exercises progspace/build-id resolution, and copy-vs-string-return semantics are central.
