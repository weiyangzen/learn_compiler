# Research: sources/bpftrace/src/ast/async_ids.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/async_ids.h`
Purpose: monotonic ID allocator for async codegen categories plus reset snapshots. Important symbols: `FOR_LIST_OF_ASYNC_IDS` macro list, per-category counters/accessors, and `create_reset_ids()` lambda that restores captured state. Dependencies/integration: likely used by LLVM codegen when emitting helper calls/events that need deterministic temporary IDs. Risks/study notes: macro-driven list is the single source of truth; adding IDs changes generated state shape and reset behavior everywhere.
