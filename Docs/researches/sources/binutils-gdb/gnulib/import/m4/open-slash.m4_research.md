# Research: sources/binutils-gdb/gnulib/import/m4/open-slash.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/open-slash.m4`
Purpose: test whether `open` rejects trailing slashes correctly. Important symbols: `gl_OPEN_TRAILING_SLASH_BUG`, `gl_cv_func_open_slash`, `OPEN_TRAILING_SLASH_BUG`. Dependencies: `AC_CANONICAL_HOST`, `lstat`, `GL_MDA_DEFINES`, runtime file/symlink tests. Integration role: feeds `open.m4` replacement decisions and documents path-parsing bugs for replacement code. Risks: symlink case only runs if `lstat` exists; cross-compilation falls back to OS-family guesses. Study notes: the probe covers both “create file with slash” and symlink-with-slash cases.
