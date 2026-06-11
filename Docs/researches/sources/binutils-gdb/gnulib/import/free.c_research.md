# Research: sources/binutils-gdb/gnulib/import/free.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/free.c`
Purpose: replacement `free` wrapper that preserves `errno` on platforms where `free` is not POSIX-compliant about doing so. It also works around a specific GCC LTO optimization bug.

Important symbols: `rpl_free`, `HAVE_FREE_POSIX`. The GCC-only branch stores `errno` twice and indexes through `err[errno == 0]` to defeat bad optimization.

Dependencies: `<stdlib.h>`, `<errno.h>`. Integration role is libc hygiene for callers that rely on `free` not clobbering error status.

Risks/study notes: the `#undef free` function-definition style is deliberate so macro redirection does not recurse. This is a behavioral portability shim, not a memory-management change.
