# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-completion.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-completion.py`
Python-side command-completion fixture for GDB commands. It registers multiple `gdb.Command` subclasses to exercise completion modes from constructor-time `gdb.COMPLETE_FILENAME`, dynamic `complete()` returns of `None`, completion constants, explicit candidate lists, and exception paths (`CompleteBrkCharException`, `CompleteRaiseException`); risk/study point is that behavior depends on GDB’s distinction between break-character probing (`word is None`) and normal completion calls.
