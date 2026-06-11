# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-commands-breakpoint.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-commands-breakpoint.py`
Python breakpoint subclass that prepends Python callbacks into the `commands` string automatically. `PyCommandsBreakpoint` tracks instances by number and rewrites `commands` to run `run_py_commands`; `TestBreakpoint` updates an internal `var`, auto-continues, and disables extra commands after the third stop. Depends on GDB Python breakpoint semantics. Study note: overriding `__setattr__` for `commands` is the core trick.
