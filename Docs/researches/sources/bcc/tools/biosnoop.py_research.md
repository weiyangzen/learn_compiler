# Research: sources/bcc/tools/biosnoop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/biosnoop.py`
Purpose: block I/O tracer that emits per-request latency, sector, bytes, read/write flag, optional queue time, disk filter, and optional sequential/random pattern.
Important symbols/config: embedded BPF uses `start`, `infobyreq`, optional `last_sectors`, and `events`; keys are `(dev,rwflag,sector)` to correlate start/completion; runtime rewrites `__RQ_DISK__`, `DISK_FILTER`, and `##QUEUE##`; prefers block tracepoints and falls back to kprobes.
Dependencies/integration: depends on BCC `BPF`, `/dev/<disk>` stat info, and `/proc/diskstats` for major/minor to name mapping; integrates with kernel block layer variants via `kernel_struct_has_field`, `tracepoint_exists`, and `get_kprobe_functions`.
Risks/study notes: correlation by `(dev,rwflag,sector)` can collide across reused requests or identical sectors; pattern classification compares current sector to prior end sector and is simplistic; missing start entries are silently dropped; output name defaults to `?` when issuer capture was missed.
