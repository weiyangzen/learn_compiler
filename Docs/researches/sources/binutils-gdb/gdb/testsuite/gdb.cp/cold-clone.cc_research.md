# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/cold-clone.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cold-clone.cc`
Purpose: testcase around clone suppression/cold-clone naming. Symbols/deps: includes `"attributes.h"`, globals `a/b/c`, and `foo`/`bar` marked `used`, `noinline`, and `ATTRIBUTE_NOCLONE`. Role/risks/notes: debugger-facing symbol generation is the target; aborts guard against optimizer/runtime paths that would invalidate assumptions.
