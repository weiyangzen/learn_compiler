# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/coredump-filter.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/coredump-filter.c`
Purpose: creates several mapping classes to test `/proc/self/coredump_filter` and `MADV_DONTDUMP` behavior. Key symbols/config: helper `do_mmap`, mappings `private_anon`, `shared_anon`, `dont_dump`, exported `set_coredump_filter()`. Dependencies/integration: Linux `mmap`, `madvise`, `/proc/self/coredump_filter`. Risks/study notes: Linux-specific and assumes writable procfs entry; `assert_perror(errno)` after `madvise` is slightly unusual because success implies `errno` should be ignored.
