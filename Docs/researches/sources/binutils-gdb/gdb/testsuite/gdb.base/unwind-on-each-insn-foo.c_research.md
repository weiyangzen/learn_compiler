# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-foo.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-foo.c`
Purpose: source counterpart for the unwind-on-each-instruction assembly tests. It defines trivial `foo(const char *)` and `bar(const char *)` calling `foo(s)`, supplying canonical source lines for the assembler-produced debug info. Study note: semantics are irrelevant; source/line identities are what matter.
