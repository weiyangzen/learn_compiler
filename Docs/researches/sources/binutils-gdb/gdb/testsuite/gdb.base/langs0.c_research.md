# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/langs0.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/langs0.c`
C-side portion of a mixed-language regression. It declares external Fortran-style `fsub_`, defines `csub`, oddly named `langs0__2do`, and checks for expected combined result `5003`; integration role is cross-language call chains and name mangling. Risk is dependence on companion translated Fortran/C++ files.
