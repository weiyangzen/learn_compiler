# Research: sources/binutils-gdb/gnulib/import/mkdir.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/mkdir.c`
Purpose: `rpl_mkdir` works around trailing-slash and `.`/`..` bugs by normalizing path strings before calling the real `mkdir`. Important config: Windows remaps `mkdir(name,mode)` to `_mkdir(name)`, optional `FUNC_MKDIR_DOT_BUG`, and helpers from `"dirname.h"` (`strip_trailing_slashes`, `last_component`); it also disables recursive `rpl_mkdir` macro substitution with `#undef mkdir`. Integration role: wrapper used when native `mkdir` is non-POSIX; risks/study notes: path mutation requires allocation on trailing-slash inputs, and the dot-component check intentionally returns `EEXIST`/failure rather than delegating.
