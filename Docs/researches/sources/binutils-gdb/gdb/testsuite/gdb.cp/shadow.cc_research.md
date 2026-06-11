# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/shadow.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/shadow.cc`
Purpose: name-shadowing stress case. It layers namespace `A::x`, global `x`, member `B::x`, and nested block locals `x`, with `using namespace A` and `using A::x` inside progressively deeper scopes; `y` and marker comments identify locations. Study note: this is a precise fixture for lookup precedence and shadow reporting.
