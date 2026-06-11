# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpls.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpls.cc`
Comprehensive C++ linespec/completion corpus with overloaded functions, anonymous and nested namespaces, template functions/structs, const overloads, incomplete scope-colon examples, ambiguous prefixes, labels, global-vs-data prefix collisions, operator<, and `not_really_main` as the execution root. It integrates as the central symbol soup for many completion tests; the risk is that even small renames can invalidate many independent expectations.
