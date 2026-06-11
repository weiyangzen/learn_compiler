# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/scope0.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/scope0.c`
Purpose: large scope-and-storage-class test covering file statics, function statics, many locals, and nested block scopes. Key pieces are globals `filelocal*`, `autovars()` with 100 locals to resist optimization, `localscopes()` with shadowed `localval` variables and `marker1..4`, plus `usestatics()`/`useit*()` to keep symbols emitted; integration depends on externs `init1` and `foo` from `scope1.c`. Risk/study note: much of the code exists solely to preserve debug-visible scope structure under aggressive optimization.
