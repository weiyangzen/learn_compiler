# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn.c`
Minimal driver that declares external `foo`/`bar` and calls both from `main`. Its role is to supply a normal C entry point while the interesting unwind behavior lives in separately linked assembly. Risk is low in the C itself; study focus should be the cross-file linkage contract and call order.
