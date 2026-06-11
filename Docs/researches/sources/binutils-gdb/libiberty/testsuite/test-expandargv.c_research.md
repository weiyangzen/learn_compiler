# Research: sources/binutils-gdb/libiberty/testsuite/test-expandargv.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/testsuite/test-expandargv.c`
- Purpose: data-driven test harness for `expandargv`, with extra direct tests for `buildargv`.
- Important symbols/config: `test_data[]` embeds file contents plus before/after argv vectors; `\b` is a sentinel converted to embedded NUL by `run_replaces`; temp files follow `FILENAME_PATTERN`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h` helpers like `dupargv`, `freeargv`, `buildargv`, `expandargv`, `xstrerror`. Coverage is good for line endings, quoting, empty args, and backslash-newline handling. Tests assume writable cwd and execute in-place file I/O.
