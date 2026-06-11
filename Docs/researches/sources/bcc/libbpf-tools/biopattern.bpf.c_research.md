# Research: sources/bcc/libbpf-tools/biopattern.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biopattern.bpf.c`
- Purpose/role: classifies block completions as sequential vs random and counts bytes per device.
- Key points: `counters` is keyed by device ID and stores `last_sector`, `bytes`, `sequential`, `random`; the tracepoint handler switches between `trace_event_raw_block_rq_completion___x` and `..._complete___x` via `has_block_rq_completion()`. Risks/study notes: “sequential” is inferred from exact sector continuity (`last_sector == sector`), so merged/reordered I/O patterns can skew the simple classification.
