# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-break-qualified.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-break-qualified.cc`
Qualified-breakpoint target defining `NS::func(int)`, `foo::func(long)`, and global `func(char)`, all called from `main`. It gives MI a clean overload-by-scope matrix where qualification matters more than parameter matching.
