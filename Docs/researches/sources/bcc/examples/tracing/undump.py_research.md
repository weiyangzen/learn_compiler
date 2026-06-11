# Research: sources/bcc/examples/tracing/undump.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/undump.py`
Purpose: captures UNIX domain socket packet payloads from `unix_stream_read_actor` and prints them either as spaced hex bytes or a wrapped hexdump string. It supports optional PID filtering.

Important symbols/configuration: eBPF uses `BPF_PERCPU_ARRAY(unix_data, struct recv_data_t, 1)` as scratch space and `BPF_PERF_OUTPUT(unix_recv_events)` for delivery; payloads are capped at `MAX_PKT = 512`. Python patches `FILTER_PID`, decodes the perf event struct, and formats payload according to `--hexdump`.

Dependencies/integration/risk/study notes: the script is kernel-layout-sensitive by design, as the header comment states; it dereferences `struct sk_buff` internals and hooks a specific helper function. The local `ret = PT_REGS_RC(ctx)` is unused, suggesting either a copy/paste artifact or unfinished error-path logic.
