# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-events.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-events.py`
Event-registration script covering many GDB Python event classes. It defines handlers for stop/signal/breakpoint/exit/continue/new-objfile/clear-objfiles/inferior-call/register-changed/memory-changed and command entry points `test-events`, `test-objfile-events`, and `test-exiting-event`; study notes are the use of `hasattr(event, "exit_code")` for cross-version compatibility and the explicit error-in-handler path for `gdb_exiting`.
