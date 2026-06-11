# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/next.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/next.py`
- Purpose: implements DAP stepping/continue requests: `next`, `stepIn`, `stepOut`, and `continue`.
- Important symbols/config: `_handle_thread_step` selects the target thread and best-effort sets `scheduler-locking on/off`; `stepOut` uses `finish &`, while continue/step commands go through `exec_and_expect_stop`.
- Dependencies/integration/risks: depends on `.events`, `.state.set_thread`, `.startup.exec_and_log`; single-thread stepping is target-dependent, failure to set scheduler locking downgrades guarantees, and `finish &` relies on selected-frame state.
