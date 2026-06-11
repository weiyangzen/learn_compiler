# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/break-f-std-string.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/break-f-std-string.cc`
Breakpoint-name fixture for `void f(std::string s)`, with compatibility typedef glue for older GCC/libstdc++ C++11 ABI combinations where `std::string` lived only under `std::__cxx11`. The source is about symbol spelling and breakpoint resolution, not runtime behavior. Risk is library ABI/version dependence, which the preprocessor workaround explicitly addresses.
