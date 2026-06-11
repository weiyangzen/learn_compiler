# Research: sources/binutils-gdb/gnulib/import/m4/visibility.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/visibility.m4`
Detects support for `-fvisibility=hidden` and simple GCC/clang visibility attributes. `gl_VISIBILITY` first checks whether `-Werror` is usable with the existing flags, then compiles a sample using hidden/default visibility on functions and variables, finally exporting `CFLAG_VISIBILITY`, `HAVE_VISIBILITY`, and a preprocessor definition. Integration role is ABI-related: this macro controls symbol export discipline for shared-library builds.
