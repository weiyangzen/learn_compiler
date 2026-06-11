# Research: sources/bcc/tools/funcinterval.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/funcinterval.py`
- Purpose: measures interval between successive hits of the same function/tracepoint and prints a log2 histogram, using a single `start` timestamp slot and `BPF_HISTOGRAM(dist)`.
- Important symbols/config: pattern parsing is simpler than `funccount` and distinguishes only kernel function, `elf:symbol` uprobe, or `tracepoint`; time unit scaling is inserted through `FACTOR`, with `-u/-m` controlling output label.
- Dependencies/integration: attaches one entry probe only (`kprobe`, `uprobe` with `sym_re`, or `tracepoint`), then computes `delta = now - previous_timestamp` on each hit and updates the histogram.
- Risks/study notes: `BPF_HASH(start, u32, u64, 1)` uses a single global index `0`, so intervals are global across all matching contexts, not per-thread or per-function; this makes multi-threaded or multi-symbol matches harder to interpret.
