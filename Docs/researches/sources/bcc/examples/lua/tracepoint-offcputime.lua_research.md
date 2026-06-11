# Research: sources/bcc/examples/lua/tracepoint-offcputime.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/tracepoint-offcputime.lua`
- Purpose: off-CPU summarizer using a sched tracepoint instead of kprobe.
- Key symbols/config: `starts`, `counts`, and `stack_traces` maps; tracepoint handler updates sleep start for `prev_pid`, computes delta for `next_pid`, captures a stack ID, and aggregates microseconds.
- Integration/risk/study notes: symbolization is done by eagerly parsing `/proc/kallsyms`; map sizes are tiny (“made smaller to fit default memory limits”), so collisions/eviction are likely in busy workloads.
