# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/recurse.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/recurse.c`
Purpose: recursive watchpoint/scope-lifetime test. Key symbols: static `recurse(int a)` with local `b`, recursive multiplication `b *= recurse(a - 1)`, and `main()` calling `recurse(10)`. Dependencies/integration: standalone. Risks/study notes: local `b` goes in and out of scope across recursive frames, which is exactly what watchpoint cleanup/liveness tests need.
