# Research: sources/binutils-gdb/gnulib/import/m4/strtok_r.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/strtok_r.m4`
Checks for `strtok_r` presence, declaration, and a specific glibc 2.7 optimizer-triggered crash. `gl_FUNC_STRTOK_R` sets `HAVE_STRTOK_R`, may set `UNDEFINE_STRTOK_R` instead of full replacement because the bug is in a macro/header expansion rather than libc code, and tracks `HAVE_DECL_STRTOK_R`. Integration depends on `AC_C_RESTRICT`, host canonicalization, and runtime probing; the interesting detail is gnulib’s choice to undefine the macro wrapper rather than replace the function.
