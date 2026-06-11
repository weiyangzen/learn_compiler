# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dlmopen-lib-dep.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dlmopen-lib-dep.c`
Purpose: dependency DSO exporting a visible global for namespace-loading tests. Key symbols/config: `__attribute__((visibility("default"))) int gdb_dlmopen_glob = 1;`. Dependencies/integration: consumed by `dlmopen-lib.c`. Risks/study notes: symbol visibility is the key, not behavior.
