# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/inline.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/inline.c`
Very small inline-function testcase with two always-inline statics, `foo` and `foo2`, both called from `main`. Important configuration is the use of `__attribute__((always_inline))` on one plain-static and one `static inline` function, likely checking debugger treatment of inlined subprogram metadata variants. Risk is compiler sensitivity if the harness does not constrain optimization/debug flags.
