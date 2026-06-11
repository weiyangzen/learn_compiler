# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dlmopen-lib-dep.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dlmopen-lib-dep.c`
Tiny dependency library exporting visible global `gdb_dlmopen_glob = 1`. It exists so another DSO can reference a data symbol across namespaces during `dlmopen` tests; visibility is the key configuration.
