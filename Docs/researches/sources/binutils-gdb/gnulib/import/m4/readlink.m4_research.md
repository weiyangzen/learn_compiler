# Research: sources/binutils-gdb/gnulib/import/m4/readlink.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/readlink.m4`
Purpose: validate `readlink` declaration and semantics. Important symbols: `gl_FUNC_READLINK`, `HAVE_READLINK`, `REPLACE_READLINK`, `READLINK_TRAILING_SLASH_BUG`, `READLINK_TRUNCATE_BUG`, `gl_FUNC_READLINK_SEPARATE`. Dependencies: `gl_UNISTD_H_DEFAULTS`, `AC_CANONICAL_HOST`, symlink creation tests. Integration role: ensures replacement when trailing-slash or truncation behavior is wrong, or when prototype width is wrong. Risks: cross guesses based on OS family; declaration check is compile-time only but crucial for ABI correctness. Study notes: the “separate” variant prepares independent compilation without setting replacement flags.
