# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-union.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-union.cc`
Anonymous-union and anonymous-struct-member test. `Foo` contains several anonymous unions, an inner named struct `X`, and overlapping fields like `paper`, `pebble`, and `mux`; `main` writes through different anonymous-member names and also defines a local anonymous union. Integration role is C++ expression/member lookup across anonymous aggregates; risk is compiler-specific member injection rules in debug info.
