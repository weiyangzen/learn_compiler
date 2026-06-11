# Research: sources/bcc/examples/tracing/disksnoop.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/disksnoop.py`
- Purpose: basic disk I/O latency tracer printing operation type, size, and latency.
- Key symbols/config: `start` hash keyed by `struct request *`; entry probes on request start, completion probes on request done; user space decodes `cmd_flags` to `W/M/R`.
- Integration/risk/study notes: classic BCC example; kernel fallback logic mirrors `bitehist.py`.
