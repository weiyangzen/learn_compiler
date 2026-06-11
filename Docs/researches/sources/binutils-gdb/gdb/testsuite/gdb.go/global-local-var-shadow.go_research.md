# Research: sources/binutils-gdb/gdb/testsuite/gdb.go/global-local-var-shadow.go

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.go/global-local-var-shadow.go`
Go shadowing test with global `st` and a local `st := "Hello, world!"` inside `main`. Its role is to verify that GDB distinguishes local and global bindings with identical names; the breakpoint is on the local print, and the main risk is only name-resolution ambiguity by design.
