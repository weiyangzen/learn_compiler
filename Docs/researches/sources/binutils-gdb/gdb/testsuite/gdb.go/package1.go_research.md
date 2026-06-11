# Research: sources/binutils-gdb/gdb/testsuite/gdb.go/package1.go

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.go/package1.go`
Main package for cross-package symbol tests; it imports local package `package2`, prints a message, and calls `package2.Foo()`. The dependency on a sibling package is the whole point, letting the debugger inspect package-qualified names and source mapping across packages.
