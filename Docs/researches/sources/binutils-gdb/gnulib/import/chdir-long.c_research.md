# Research: sources/binutils-gdb/gnulib/import/chdir-long.c

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/chdir-long.c`
Purpose: implements `chdir_long`, a path-length workaround that walks a long pathname in chunks using `openat`/`fchdir` instead of a single `chdir`. Important pieces are `struct cd_buf`, `cdb_advance_fd`, `find_non_slash`, and the `PATH_MAX`-aware slash splitting logic. Integration role is portability for systems where long absolute/relative pathnames fail with `ENAMETOOLONG`. Risks: mutates the input buffer temporarily, depends on directory-opening flags and `memrchr`, and still fails if any single component itself exceeds limits.
