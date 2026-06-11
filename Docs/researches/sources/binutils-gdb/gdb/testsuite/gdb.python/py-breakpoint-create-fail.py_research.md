# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint-create-fail.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint-create-fail.py`
Python script verifying failed breakpoint construction is safe. `MyBP` subclasses `gdb.Breakpoint`, but the test tries `MyBP("does_not_exist", gdb.BP_WATCHPOINT)` and expects `RuntimeError`; `stop()` would print if wrongly invoked. Depends on GDB Python breakpoint API. Study note: this catches misbehavior where partial breakpoint objects might survive failed creation.
