# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-struct.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-struct.cc`
Anonymous-struct typedef fixture using class members with constructors/destructors (`C`, `C2`, template `C3<int>`) embedded inside unnamed structs typedef’d to `t`, `t2`, and `t3`. Globals `v`, `X::v2`, and `v3` force instantiation and debug info for anonymous aggregate types with nontrivial members. Risk is template/debug-name rendering.
