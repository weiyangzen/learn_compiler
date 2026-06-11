# Research: sources/bcc/libbpf-tools/biolatency.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biolatency.bpf.c`
- Purpose/role: measures block I/O latency and accumulates log2 histograms, optionally per disk or per `cmd_flags`.
- Key points: `start` maps `struct request * -> start timestamp`, `hists` maps `struct hist_key -> struct hist`, and `trace_rq_start`/`handle_block_rq_complete` implement the timing window; it supports both `tp_btf/*` and `raw_tp/*` tracepoints and uses `core_fixes.bpf.h` for `get_disk`. Risks/study notes: correctness depends on matching request lifecycle events, `targ_single` selects old/new tracepoint ABI, and queued-time semantics change when `targ_queued` skips issue-side recording under elevators.
