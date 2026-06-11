# Research: sources/binutils-gdb/gold/testsuite/undef_symbol.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/undef_symbol.cc`
- Purpose: deliberately creates an undefined reference to global `a` via static object construction.
- Symbols/config: `extern int a`, class `Foo`, static `foo`. Integration: linked into a shared object to ensure gold reports undefined-reference errors with debug info present. Risk/study: undefined reference is in constructor initialization, not in `main`.
