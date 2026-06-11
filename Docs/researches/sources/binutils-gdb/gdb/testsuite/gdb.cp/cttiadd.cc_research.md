# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd.cc`
Purpose: cross-TU template instantiation testcase. Symbols/deps: template `add`, local uses on `unsigned char/int/float`, and external calls to `add1`, `subr2`, `subr3`. Role/risks/notes: integration depends on sibling files; this TU supplies the canonical `add` definition and a marker call site.
