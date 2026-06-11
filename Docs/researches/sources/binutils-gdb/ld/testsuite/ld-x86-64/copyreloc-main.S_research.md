# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/copyreloc-main.S

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/copyreloc-main.S`
Executable-side copy relocation check. `main` compares `a_glob(%rip)` against `2` and returns nonzero if different. Integration is verifying that the main executable sees the copied data symbol correctly from the shared library. Study note: no libc needed; return code encodes pass/fail.
