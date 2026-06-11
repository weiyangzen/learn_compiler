# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-no-threads.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-no-threads.c`
Purpose: crashes in a no-thread situation to validate core handling when thread notes are absent/modified. Key symbols/config: `crashfunc_global`, local `crashfunc()` abort path. Dependencies/integration: paired with `corefile-no-threads.py`. Risks/study notes: simple by design; useful symbol is the global retained past abort.
