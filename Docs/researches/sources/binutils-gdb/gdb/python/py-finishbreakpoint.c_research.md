# Research: sources/binutils-gdb/gdb/python/py-finishbreakpoint.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-finishbreakpoint.c`
- Purpose: implements `gdb.FinishBreakpoint` as a Python subtype of `gdb.Breakpoint`, including return-value capture and out-of-scope handling for “finish” semantics.
- Important symbols: `finish_breakpoint_object` stores cached `func_symbol`, `function_value`, `return_value`, and `initiating_frame`; `bpfinishpy_init` validates the target frame and plants a temporary breakpoint at the caller PC; `bpfinishpy_pre_stop_hook` computes `return_value` with `get_return_value`; `bpfinishpy_post_stop_hook` disables and marks the breakpoint for deletion; `bpfinishpy_detect_out_scope_cb` detects when execution leaves the initiating frame; `finish_breakpoint_object_type` exposes `return_value`.
- Dependencies: frame APIs (`frame_object_to_frame_info`, `get_prev_frame`, `frame_unwind_caller_id`), breakpoint APIs (`create_breakpoint`, `disable_breakpoint`, `delete_breakpoint`), Python bridge helpers, observer hooks (`normal_stop`, `inferior_exit`), and symbol/value conversion helpers.
- Integration role: ties Python finish breakpoints into GDB’s stop/delete lifecycle and observer system; coordinates with generic breakpoint machinery through `gdbpy_breakpoint_object`.
- Risks: many paths intentionally swallow exceptions when probing return types/values, so Python may silently lose `return_value`; frame validity is sensitive around inline/dummy/outermost frames; out-of-scope detection depends on frame IDs and current program space.
- Study notes: focus on the three hook phases (`init`, `pre_stop`, `post_stop`) and the separate out-of-scope path; this file is a good example of mixing Python callbacks with GDB observer cleanup.
