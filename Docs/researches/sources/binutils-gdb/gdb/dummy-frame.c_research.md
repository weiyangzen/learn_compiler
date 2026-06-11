# Research: sources/binutils-gdb/gdb/dummy-frame.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dummy-frame.c`
Purpose: manages synthetic “dummy” frames used around inferior function calls, including unwinding support, destructor callbacks, and cleanup on inferior creation. Important symbols: `dummy_frame_push`, `dummy_frame_pop`, `dummy_frame_discard`, `register_dummy_frame_dtor`, `dummy_frame_unwind`, `default_dummy_id`, and the private `dummy_frame_stack`. Dependencies: infcall suspend/restore state, frame unwinding API, breakpoints, regcache snapshots, thread tracking, and observer hooks. Integration role: this is the stateful glue that lets GDB call into the inferior and later reconstruct/register-unwind the synthetic call frame safely. Risks/study notes: global linked-list storage spans threads, so lookups key on both `frame_id` and `thread`; `pop_dummy_frame` restores registers and deletes momentary return breakpoints, while discard skips register restoration; stale frames are explicitly possible after abnormal control flow.
