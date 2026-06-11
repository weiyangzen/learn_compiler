# Research: sources/binutils-gdb/gdbserver/mem-break.cc

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/mem-break.cc`
- Purpose: Central breakpoint/watchpoint/fast-tracepoint state manager for `gdbserver`, including target-side conditions/commands and memory shadowing logic.
- Important symbols/configuration: `raw_breakpoint` is the physical breakpoint keyed by `(pc, raw_type, kind)` with `old_data` shadow bytes and `inserted` state; `breakpoint` is the higher-level logical node; `gdb_breakpoint`, `other_breakpoint`, `single_step_breakpoint`; `fast_tracepoint_jump`; `MAX_BREAKPOINT_LEN = 8`.
- Dependencies: `regcache.h`, `ax.h`, `mem-break.h`, target hooks like `the_target->insert_point/remove_point/sw_breakpoint_from_kind`, memory helpers `read_inferior_memory`/`target_write_memory`, agent-expression parser/evaluator.
- Integration role: services RSP `Z`/`z` semantics, deduplicates raw code breakpoints, refcounts shared low-level state, overlays software breakpoints on top of fast tracepoint jumps, runs target-side conditions/commands, and provides step-over support via temporary uninsertion/reinsertion.
- Memory layering: `check_mem_read` restores original bytes into read buffers; `check_mem_write` updates shadow copies first, then re-applies inserted jump/trap bytes. Ordering is explicit: fast tracepoint jumps first, software breakpoint traps on top.
- Risks: correctness depends on careful `inserted` state transitions, reference counts, and list synchronization; disabled breakpoints are marked with `inserted < 0` and lazily deleted; clone logic deep-copies raw breakpoints rather than preserving aliasing, which is correct for process cloning but worth auditing when semantics change.
- Study notes: understand the three layers separately: raw breakpoint insertion/removal, logical breakpoint ownership/refcounting, and memory-shadow reconciliation. `validate_breakpoints` protects against solib unload/reload invalidating shadow memory.
