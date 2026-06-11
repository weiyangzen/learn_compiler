# Research: sources/bcc/libbpf-tools/bitesize.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bitesize.bpf.c`
- Purpose/role: builds per-comm histograms of block request sizes, optionally filtered by device and process name prefix.
- Key points: `comm_allowed` compares current comm against rodata `targ_comm`; `trace_rq_issue` uses `get_disk(rq)` for device filtering and buckets `rq->__data_len / 1024` via `log2l`. Risks/study notes: direct `rq->__data_len` access assumes visible request layout, comm filtering is prefix-based rather than exact-length aware, and aggregation is only by comm, not PID.
