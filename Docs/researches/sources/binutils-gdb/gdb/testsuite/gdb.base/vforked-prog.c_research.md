# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vforked-prog.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vforked-prog.c`
Simple executable launched by the `TEST_EXEC` path of `vfork-follow-parent.c`. It creates a `const char *volatile s` string and returns, giving GDB a predictable post-`exec` symbol/value target. Risk is minimal; the `volatile` qualifier is the relevant study note because it discourages aggressive optimization-away.
