# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dlmopen-ns-ids-lib.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dlmopen-ns-ids-lib.c`
Purpose: namespace-ID test DSO with its own namespace-local global state. Key symbols/config: `gdb_dlmopen_glob = 0`, exported `inc(int)`. Dependencies/integration: loaded repeatedly by `dlmopen-ns-ids-main.c`. Risks/study notes: repeated loads into new namespaces are the core behavior.
