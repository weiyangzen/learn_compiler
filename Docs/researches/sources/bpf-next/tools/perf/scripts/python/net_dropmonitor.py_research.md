# Research: sources/bpf-next/tools/perf/scripts/python/net_dropmonitor.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/net_dropmonitor.py`
- Purpose: aggregates `skb:kfree_skb` drop locations and resolves them to kernel symbols for a final drop report.
- Important symbols/config: `drop_log` maps stringified instruction pointers to counts; `kallsyms` is a sorted `(address, name)` table populated at shutdown.
- Dependencies/integration: depends on `/proc/kallsyms` readability and perf event handler `skb__kfree_skb`; uses a custom binary search in `get_sym()`.
- Risks/study notes: symbolization is deferred to `trace_end()`, so failures leave raw addresses only; broad exception handling suppresses file and update errors; no per-reason/protocol breakdown, only location counts.
