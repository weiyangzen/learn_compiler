# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-prompt.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prompt.c`
Long-sleep attach target. It loops with `sleep(1)` for about two minutes so GDB can attach and test prompt/interpreter interactions against a live inferior; timing makes it inherently slower/more environment sensitive.
