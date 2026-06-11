# Research: sources/binutils-gdb/gold/testsuite/copy_test.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/copy_test.cc`
Main executable for copy-relocation testing, referencing `b`, `l`, and protected `ip` from DSOs while also misaligning BSS with `static char c`. It checks correct values, alignment of copied `long long l`, and non-copy handling of protected `ip` via pointer indirection.
