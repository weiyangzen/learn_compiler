# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/pause.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/pause.py`
- Purpose: minimal DAP `pause` implementation.
- Important symbols/config: issues `interrupt -a` through `exec_and_expect_stop(..., True)` and declares `response=False`, `expect_stopped=False`.
- Dependencies/integration/risks: behavior is coupled to `events._expected_pause` so SIGINT/SIGSTOP can be translated to DAP reason `pause`.
