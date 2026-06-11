# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/break-template-cast.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/break-template-cast.cc`
Template-symbol parsing regression: explicit instantiations like `foo<(enum_test)1>()` and potentially `foo<(enum_test)0>()` generate names containing `"<("` inside template args. The test exists to ensure GDB can hash/search such symbols without confusing template syntax with operators. Risk is compiler-dependent mangled/source spellings for enum template arguments.
