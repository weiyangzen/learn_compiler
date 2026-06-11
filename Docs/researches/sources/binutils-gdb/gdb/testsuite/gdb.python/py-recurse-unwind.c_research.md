# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-recurse-unwind.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-recurse-unwind.c`
Simple call chain `aaa -> bbb -> ccc` inside a loop for recursive-unwinder tests. It just provides stack structure; recursion detection logic lives entirely in the paired Python unwinder.
