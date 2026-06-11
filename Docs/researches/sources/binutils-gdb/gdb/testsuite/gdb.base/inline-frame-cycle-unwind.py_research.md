# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/inline-frame-cycle-unwind.py

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/inline-frame-cycle-unwind.py`
Registers a custom GDB unwinder that fabricates a frame cycle at selected levels by reusing saved frame IDs and forwarding registers unchanged. Important state is `stop_at_level`, captured `frame_ids`, `FrameId`, and `TestUnwinder`; integration role is negative testing of GDB’s cycle detection in inline/unwind stacks. Study note: it assumes the exact 7-frame stack shape documented in comments.
