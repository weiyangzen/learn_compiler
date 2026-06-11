# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/pc-not-saved.py

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/pc-not-saved.py`
Purpose: GDB Python unwinder test helper that intentionally claims `break_bt_here` frames without supplying caller register recovery, exercising backtrace behavior when previous PC is unavailable. Key symbols: global cache `break_bt_here_frame_id`, setup hook `set_break_bt_here_frame_id(pc, cfa)`, and `break_unwinding(Unwinder).__call__`, which matches frames by `pc` -> `gdb.block_for_pc` -> function name string `"break_bt_here"` and returns `pending_frame.create_unwind_info(...)`. Dependencies/integration: uses `gdb` and `gdb.unwinder` APIs and must be loaded by a DejaGnu/GDB test that first computes a valid `FrameId`; it registers itself globally with `register_unwinder(None, ..., True)`. Risks/study notes: behavior depends on canonical `pc` register naming and symbolized function lookup; if the cached frame id is not seeded or symbols are optimized out, the unwinder becomes inert, which is intentional for test control.
