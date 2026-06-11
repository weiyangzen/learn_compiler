# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-buildid.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-buildid.c`
Purpose: main executable for build-id/corefile tests, either linked against a shared helper or using a local crashing implementation. Key symbols/config: `TEST_SHARED` switches between external `shlib_function()` and local `crashfunc()`. Dependencies/integration: build-time macro controls whether crash originates in main or shared library. Risks/study notes: return from `abort()` path is intentionally unreachable but preserves symbol/value context.
