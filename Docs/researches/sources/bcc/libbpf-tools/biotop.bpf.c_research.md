# Research: sources/bcc/libbpf-tools/biotop.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biotop.bpf.c`
- Purpose/role: aggregates block I/O totals by process, device, and read/write direction to support a “top” view.
- Key points: `start` stores start timestamp and data length per request, `whobyreq` stores `{pid,name}`, and `counts` aggregates `struct val_t` by `struct info_t`; `trace_start` and `trace_done` wrap the request lifetime. Risks/study notes: PID filtering is checked both at request start and completion, so mismatched producer/completer context can drop attribution, and aggregation depends on `get_disk(req)` succeeding.
