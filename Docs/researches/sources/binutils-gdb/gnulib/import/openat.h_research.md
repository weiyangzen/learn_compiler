# Research: sources/binutils-gdb/gnulib/import/openat.h

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/openat.h`
Purpose: public declarations and small inline convenience wrappers around `openat`-family APIs. Important pieces: `openat_permissive`, `openat_needs_fchdir`, fatal helpers, and inline wrappers `chownat`, `lchownat`, `chmodat`, `lchmodat`, deprecated `statat`/`lstatat`; configuration gates on `HAVE_OPENAT`, `GNULIB_CHOWNAT`, `GNULIB_CHMODAT`, `GNULIB_STATAT`. Integration role: front door for consumers of gnulib’s at-function portability layer; study note: many wrappers are thin aliases over `f*at` with flags hardcoded.
