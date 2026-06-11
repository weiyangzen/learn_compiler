# Research: sources/binutils-gdb/gnulib/import/filenamecat-lgpl.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/filenamecat-lgpl.c`
Purpose: allocate and build a concatenated path from `dir` and `base` while preserving filesystem semantics. It inserts `/` or, in root-plus-slash cases, `.`.

Important symbols: `mfile_name_concat`, `last_component`, `base_len`, `ISSLASH`. `base_in_result` exposes the pointer to the copied basename inside the new buffer.

Dependencies: `filenamecat.h`, `basename-lgpl.h`, `filename.h`, `malloc`, `memcpy`/`mempcpy`. Integration role is a safe path join primitive used by callers that need exact shell/filesystem-equivalent behavior.

Risks/study notes: it does not normalize paths; it preserves caller input structure. The `"root" + "/foo" -> "/./foo"` rule is a subtle POSIX portability fix that is easy to miss.
