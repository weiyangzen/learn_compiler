# Research: sources/bcc/examples/tracing/mallocstacks.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/mallocstacks.py`
- Purpose: aggregates allocated byte counts by user-space stack trace for `malloc()` in a target PID.
- Key symbols/config: `calls` hash keyed by stack ID, `stack_traces` map size configurable by second CLI arg, `alloc_enter()` records `size` against `get_stackid(..., BPF_F_USER_STACK)`.
- Integration/risk/study notes: post-processing sorts by bytes and symbolizes with `b.sym(..., show_offset=True)`; no free tracking, so this measures allocation volume, not live memory.
