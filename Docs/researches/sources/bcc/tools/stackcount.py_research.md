# Research: sources/bcc/tools/stackcount.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/stackcount.py`
- Purpose: counts matching events grouped by captured kernel/user stack traces, across kprobes, uprobes, tracepoints, and USDT probes.
- Important symbols: `Probe` parses patterns (`p`, `t`, `u` forms), builds BPF text with `counts` and `stack_traces`, and optionally enables USDT probes with per-probe generated function names; `Tool` handles formatting, folded output, timestamps, durations, and filters.
- Dependencies/config: BCC `BPF` and `USDT`, regex or wildcard matching, optional PID/CPU filter for kernel probes, optional per-PID aggregation.
- Integration role: this is the generic stack-aggregation utility in the toolset, not tied to one subsystem.
- Risks/study notes: stack trace capacity is fixed at 1024 ids; user symbolization depends on the stored pid; latency is not involved despite interval output; no explicit cleanup for the latency-free `start` equivalent because counting is map-only.
