# Research: sources/binutils-gdb/gnulib/import/rmdir.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/rmdir.c`
Purpose: `rpl_rmdir` fixes trailing `/.` acceptance and remaps mingw’s wrong `EINVAL` on `"file/"` to `ENOTDIR`. Dependencies are `filename.h` for slash tests and the native `rmdir`/`_rmdir`. Integration role: narrow behavioral correction around directory removal; risk is low and centered on path-tail parsing.
