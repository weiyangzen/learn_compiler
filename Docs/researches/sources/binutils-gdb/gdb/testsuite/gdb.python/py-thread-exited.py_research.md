# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-thread-exited.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-thread-exited.py`
Thread-exited event listener. It records the first, second, and third observed `gdb.ThreadExitedEvent` summaries into globals and asserts inheritance from `gdb.ThreadEvent`; study note is that it assumes event order established by the C barrier logic.
