# Research: sources/binutils-gdb/gnulib/import/m4/openat.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/openat.m4`
Purpose: choose whether `openat` can be used natively. Important symbols: `gl_FUNC_OPENAT`, `HAVE_OPENAT`, `REPLACE_OPENAT`. Dependencies: `gl_FCNTL_H_DEFAULTS`, `gl_USE_SYSTEM_EXTENSIONS`, `gl_FUNC_LSTAT_FOLLOWS_SLASHED_SYMLINK`, `gl_PREPROC_O_CLOEXEC`, `gl_PROMOTED_TYPE_MODE_T`. Integration role: requires the intersection of `openat` presence, proper trailing-slash semantics, and `O_CLOEXEC` availability. Risks: Solaris cases are explicitly bundled into replacement due to either missing cloexec or broken slash handling. Study notes: unlike `open.m4`, this one has a compact decision table encoded in a `case` over three probe results.
