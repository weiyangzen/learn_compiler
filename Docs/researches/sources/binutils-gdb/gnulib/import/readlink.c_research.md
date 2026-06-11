# Research: sources/binutils-gdb/gnulib/import/readlink.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/readlink.c`
Purpose: either stub `readlink` as unsupported (`EINVAL` on existing paths) or wrap native `readlink` to fix trailing-slash and truncation bugs. Important config: `HAVE_READLINK`, `READLINK_TRAILING_SLASH_BUG`, `READLINK_TRUNCATE_BUG`, and use of `stat` plus a stack scratch buffer for retry. Integration role: symlink-reading portability shim; risks/study notes: the truncate workaround is explicitly “good enough for test cases,” not a full general long-link solution.
