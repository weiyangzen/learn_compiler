# Research: sources/bcc/libbpf-tools/biostacks.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biostacks.bpf.c`
- Purpose/role: captures initiating kernel stacks for block I/O and builds latency histograms keyed by `{pid,comm,dev,stack}`.
- Key points: `rqinfos` maps requests to `internal_rqinfo { start_ts, rqinfo }`, `hists` maps `struct rqinfo -> struct hist`, and `trace_start` stores stack traces via `bpf_get_stack`. Risks/study notes: key cardinality can explode because stack contents are part of the hash key, and stack capture size/availability directly affects aggregation quality.
