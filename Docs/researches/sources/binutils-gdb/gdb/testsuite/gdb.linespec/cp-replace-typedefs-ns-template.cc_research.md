# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cp-replace-typedefs-ns-template.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cp-replace-typedefs-ns-template.cc`
Namespace/template stress test where outer `using` aliases intentionally reuse names like `NS2`, `object`, `Templ1`, `Templ2`, and `AliasTempl`, shadowing the namespace components they reference. It is aimed squarely at recursive typedef-replacement and scope-resolution logic in linespec completion; the code is static and constructor-heavy only to ensure all types/symbols materialize in debug info.
