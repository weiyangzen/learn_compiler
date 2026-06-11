# Research: sources/bcc/examples/lua/task_switch.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/task_switch.lua`
- Purpose: counts task-switch pairs (`prev_pid -> curr_pid`) using `finish_task_switch`.
- Key symbols/config: `struct key_t { u32 prev_pid; u32 curr_pid; }`, `BPF_HASH(stats, ..., 1024)`, `lookup_or_try_init`.
- Integration/risk/study notes: interactive sample pauses on `io.read()` then dumps map contents; useful for demonstrating keyed counters, not a scalable long-run profiler.
