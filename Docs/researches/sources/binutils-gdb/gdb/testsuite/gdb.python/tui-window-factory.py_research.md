# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-factory.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-factory.py`
Tests factory-style TUI registration: `register_window_factory` installs `"test_window"` using a callable `TestWindowFactory` that returns `TestWindow`. Constructor/destructor prints are the important observables, making this file mainly about object lifetime, registration semantics, and cleanup ordering.
