# Research: sources/binutils-gdb/gdb/displaced-stepping.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/displaced-stepping.c`
Purpose: runtime management of displaced stepping scratch buffers, including prepare/fixup/restore flows and default target forwarding. Important symbols: `displaced_step_buffers::prepare`, `finish`, `restore_in_ptid`, `displaced_step_instruction_executed_successfully`, `debug_displaced`, and the default `target_ops` adapters. Dependencies: `gdbarch` displaced-step hooks, thread/inferior state, regcache PC read/write, target memory I/O, breakpoint range checks, and wait status classification. Integration role: provides the generic buffer allocator and cleanup logic used by arch backends that implement displaced stepping, while preserving per-thread/per-inferior bookkeeping. Risks/study notes: buffer availability is global to the `displaced_step_buffers` instance, breakpoint overlap in scratch space forces inline stepping fallback, and cleanup ordering is critical because buffer memory is restored before fixup and even on thread exit.
