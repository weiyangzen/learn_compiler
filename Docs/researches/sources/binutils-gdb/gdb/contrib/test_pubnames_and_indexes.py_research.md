# Research: sources/binutils-gdb/gdb/contrib/test_pubnames_and_indexes.py

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/test_pubnames_and_indexes.py`
- Regression test utility comparing symbol-name sets from three sources: gold-generated `.gdb_index`, GDB-generated `.gdb_index`, and GCC-produced `.debug_pubnames/.debug_pubtypes`.
- Important symbols/functions: `get_pub_info`, `get_gdb_index`, `CheckSets`, `find_executables`; workflow removes existing `.gdb_index`, asks GDB to `save gdb-index`, reinserts via objcopy, then compares sorted sets.
- Dependencies/integration: `readelf`, `objcopy`, `gdb`, and a binary built with relevant debug/index data. Risk is text-format parsing of readelf output and setwise comparison only; order and duplicate semantics are intentionally ignored.
