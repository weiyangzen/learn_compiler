# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/with-mf-main.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/with-mf-main.c`
Driver for the multi-file “with” test: it declares `extern void inc(void)` and calls it from `main`. All interesting state lives in `with-mf-inc.c`; this file’s role is to force cross-object linkage. Study note: this split contrasts with the single-file variant below.
