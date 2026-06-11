# Research: sources/binutils-gdb/gnulib/import/getcwd-lgpl.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/getcwd-lgpl.c`
Purpose: LGPL `getcwd` replacement with GNU-style `buf == NULL` allocation behavior. It defers to system `getcwd` but adds dynamic sizing.

Important symbols: `rpl_getcwd`, `GNULIB_GETCWD`. The `size == 0 && buf == NULL` path probes a 4032-byte stack buffer first, then doubles heap storage on `ERANGE`.

Dependencies: `<unistd.h>`, `<errno.h>`, `<stdlib.h>`, `<string.h>`. Integration role is a lightweight alternative when the GPL `getcwd.c` module is not in use.

Risks/study notes: unlike the full GPL implementation, this relies on system `getcwd` semantics and cannot recover from deeper system bugs. The 4032-byte temporary is intentionally chosen to avoid stack-guard-page issues.
