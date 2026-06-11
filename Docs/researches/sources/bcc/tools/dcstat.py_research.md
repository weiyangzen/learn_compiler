# Research: sources/bcc/tools/dcstat.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/dcstat.py`
Purpose: per-interval dcache reference/slow/miss counters and hit rate.
Important symbols/config: `BPF_ARRAY(stats, u64, S_MAXSTAT)` indexed by enum values; `lookup_fast` counts references, `d_lookup` return probe counts slow path and misses.
Dependencies/integration: attaches kprobe regex for `lookup_fast` and kretprobe on `d_lookup`; user space computes `/s` rates and hit%.
Risks/study notes: metric definitions are explicitly tied to then-current VFS implementation, not abstract cache semantics; hit% is `REFS-MISS` over `REFS`, so interpretation depends on component-lookup behavior.
