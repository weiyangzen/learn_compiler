# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpcompletion.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpcompletion.cc`
Tiny trampoline `main` that calls external `not_really_main()`. Its only job is to make a test executable whose interesting C++ symbols live elsewhere (`cpls.cc`), so linespec tests can resolve `main` separately from the richer symbol file.
