# Research: sources/binutils-gdb/gnulib/import/m4/lstat.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/lstat.m4`
Purpose: decide whether native `lstat` is usable or gnulib must replace it. Important symbols: `gl_FUNC_LSTAT`, `gl_FUNC_LSTAT_FOLLOWS_SLASHED_SYMLINK`, `HAVE_LSTAT`, `REPLACE_LSTAT`, `LSTAT_FOLLOWS_SLASHED_SYMLINK`. Dependencies: `AC_CANONICAL_HOST`, `gl_SYS_STAT_H_DEFAULTS`, `AC_RUN_IFELSE`, symlink creation in configure tests. Integration role: feeds `lib/lstat.c` and also other path-handling probes that depend on correct trailing-slash semantics. Risks: cross builds rely on host guesses; the meaning of “yes” in `gl_cv_func_lstat_dereferences_slashed_symlink` is subtle because POSIX-preferred behavior is dereference-and-fail, not success. Study notes: distinguish “function exists” from “trailing slash behavior acceptable”; Solaris always forces replacement.
