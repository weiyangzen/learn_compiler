# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-ns.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-ns.cc`
Tiny driver calling external `doit()`, intended to pair with anonymous-namespace-heavy definitions elsewhere. It gives a regular entry point so GDB can resolve and inspect anonymous-namespace symbols across TUs. No internal complexity.
