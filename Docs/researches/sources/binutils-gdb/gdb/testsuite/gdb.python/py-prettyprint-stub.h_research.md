# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.h

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.h`
Header declaring polymorphic-ish `struct S` with virtual destructor and member `m_i`. ABI relevance is high because the paired printer assumes `m_i` sits after a vtable pointer-sized slot.
