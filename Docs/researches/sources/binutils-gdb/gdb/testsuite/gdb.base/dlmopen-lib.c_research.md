# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dlmopen-lib.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dlmopen-lib.c`
Purpose: DSO function used to verify namespace-local symbol resolution under `dlmopen`. Key symbols/config: external `gdb_dlmopen_glob`, exported `inc(int)` using that global, breakpoint comment. Dependencies/integration: linked against the dependency DSO and loaded into various link-map namespaces. Risks/study notes: same code loaded in different namespaces should see different dependency instances.
