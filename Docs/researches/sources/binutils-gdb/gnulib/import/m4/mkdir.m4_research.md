# Research: sources/binutils-gdb/gnulib/import/m4/mkdir.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/mkdir.m4`
Purpose: test `mkdir` handling of trailing slash and trailing `./` path forms. Important symbols: `gl_FUNC_MKDIR`, `REPLACE_MKDIR`, `FUNC_MKDIR_DOT_BUG`, cache vars for slash/dot behavior. Dependencies: `gl_SYS_STAT_H_DEFAULTS`, `AC_CANONICAL_HOST`, `GL_MDA_DEFINES`, runtime directory creation tests. Integration role: selects a wrapper when platform pathname parsing deviates from POSIX. Risks: cross guesses vary by libc family and mingw/MSVC split; the dot-path bug gets a dedicated define used by replacement code. Study notes: the slash and dot probes are independent; either can force replacement.
