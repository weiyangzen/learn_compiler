# Research: sources/binutils-gdb/gdb/inline-frame.h

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/inline-frame.h`
- Purpose: public declarations for inline-frame support and the synthetic inline unwinder.
- Important symbols/configuration: `inline_frame_unwind`; state-management APIs `skip_inline_frames`, both `clear_inline_frame_state` overloads, `step_into_inline_frame`, `inline_skipped_frames`, `inline_skipped_symbol`, `frame_inlined_callees`.
- Dependencies: exposes `thread_info`, `process_stratum_target`, `bpstat`, `frame_info_ptr`, and `symbol`-based APIs without defining the implementation details.
- Integration role: lets stop/resume code clear cached hidden-inline state, and lets stack/step code query or reveal hidden inline callees.
- Risks: contract is stateful and thread-specific; callers must clear hidden state when threads/processes are resumed or replaced, or UI/step semantics become stale.
- Study notes: comments explain the user-visible policy: user breakpoints on a specific inline function suppress skipping so the stop appears “in” that inline frame.
