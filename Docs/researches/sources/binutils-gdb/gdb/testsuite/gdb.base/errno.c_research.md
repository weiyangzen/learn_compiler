# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/errno.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/errno.c`
Purpose: tests debugger treatment of `errno` versus a shadowing local named `errno`. Key symbols/config: global `errno = 42` in `main`, `shadow_errno()` after `#undef errno` with local `int errno = 36`. Dependencies/integration: `<errno.h>` macro behavior matters. Risks/study notes: the explicit `#undef errno` is the key trick; this is about symbol/macro resolution more than runtime.
