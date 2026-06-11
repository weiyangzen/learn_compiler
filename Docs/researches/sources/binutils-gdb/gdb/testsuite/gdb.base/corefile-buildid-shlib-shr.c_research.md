# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-buildid-shlib-shr.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-buildid-shlib-shr.c`
Purpose: shared library that crashes when called, for build-id/corefile lookup tests. Key symbols/config: static `crashfunc_global`, exported `crashfunc()` printing then `abort()`ing. Dependencies/integration: loaded indirectly via `corefile-buildid-shlib.c`. Risks/study notes: return after `abort()` is unreachable and only keeps a value-associated symbol around.
