# Research: sources/binutils-gdb/gdb/displaced-stepping.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/displaced-stepping.h`
Purpose: declarations and small state containers for displaced stepping. Important symbols: `displaced_step_prepare_status`, `displaced_step_finish_status`, `displaced_step_copy_insn_closure`, `buf_displaced_step_copy_insn_closure`, `displaced_step_inferior_state`, `displaced_step_thread_state`, `displaced_step_buffers`, and default forwarding helpers. Dependencies: `gdb::byte_vector`, `array_view`, thread/inferior abstractions, and `gdbarch` hook contracts. Integration role: defines the ABI between generic displaced-step management, target ops, and architecture-specific copy/fixup implementations. Risks/study notes: `thread_state` only stores original `gdbarch`, so callers must maintain surrounding invariants; `inferior_state.unavailable` is advisory and depends on arch code updating it consistently.
