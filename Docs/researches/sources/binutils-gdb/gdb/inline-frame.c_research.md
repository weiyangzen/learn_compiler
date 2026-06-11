# Research: sources/binutils-gdb/gdb/inline-frame.c

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/inline-frame.c`
- Purpose: implements synthetic inline-frame unwinding and per-thread hidden-inline-frame state so GDB can present/step through inlined functions as stack frames.
- Important symbols/configuration: `inline_state` caches `thread`, `skipped_frames`, `saved_pc`, and `function_symbols`; `inline_states` is the global per-thread store; `inline_frame_unwind` is the legacy unwinder; `skip_inline_frames`, `step_into_inline_frame`, `inline_skipped_symbol`, and `frame_inlined_callees` are the main behavior entry points.
- Dependencies: uses blocks/symbol tables (`block_for_pc`, `blockvector_for_pc`, `symbol`), frame machinery (`get_prev_frame_always`, `get_next_frame`, `frame_id`), breakpoint stop chains (`bpstat`, `breakpoint`), register cache for PC validity, and CLI maintenance command registration.
- Integration role: inserts a pseudo-unwinder that fabricates `INLINE_FRAME`s when debug info shows inline scopes; stop handling can cache skipped inline frames, and frame/step logic consults this cache to expose hidden inline callees progressively.
- Risks: state validity depends on current PC matching `saved_pc`; any stale `thread_info *` or missed cache clearing on resume/thread lifecycle would corrupt behavior. The unwinder deliberately avoids `frame_unwind_got_register` to break an ID/unwind dependency cycle; copying this pattern elsewhere would be unsafe.
- Study notes: `gather_inline_frames` and `block_starting_point_at` are the core DWARF/block-structure heuristics; `maintenance info inline-frames` is a useful diagnostic path for understanding cached vs recomputed inline state.
