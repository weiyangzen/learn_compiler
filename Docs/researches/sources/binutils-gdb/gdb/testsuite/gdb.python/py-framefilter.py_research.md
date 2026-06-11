# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter.py`
Comprehensive frame-filter testbed. It includes decorators for reversed names, dummy synthetic frames, elision (`ElidingFrameDecorator`, `ElidingIterator`, `FrameElider`), and injected errors (`ErrorInName`, `ErrorFilter`), plus an overflow-regression address mask. Key study points are filter priority, elided-frame iteration contracts, and how GDB surfaces decorator exceptions.
