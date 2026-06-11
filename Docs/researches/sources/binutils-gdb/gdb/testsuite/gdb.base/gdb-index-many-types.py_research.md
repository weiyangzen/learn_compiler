# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types.py

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types.py`
Adds GDB command `py-show-type` that looks up static type symbols by name and prints a basic struct-field summary. Dependencies are Python `gdb` APIs like `lookup_static_symbols`, `SYMBOL_TYPE_DOMAIN`, and `fields()`; integration role is validating indexed type lookup results from the companion C files. Risk/study note: it assumes struct-like types and tolerates incomplete/fieldless types via broad exception handling.
