# Research: sources/bcc/tools/biotop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/biotop.py`
Purpose: top-like block I/O summary by process/disk/direction over intervals, aggregating bytes, I/O count, and average latency.
Important symbols/config: BPF maps `start`, `whobyreq`, `counts`; summary key `info_t` includes `pid`, `rwflag`, major/minor, and `name`; `FILTER_PID` is text-substituted; batch delete support is detected via `bpf_map_ops.map_lookup_and_delete_batch`.
Dependencies/integration: uses block tracepoints when available, else start/done kprobes plus request-start probes; user space reads `/proc/loadavg` and `/proc/diskstats` for display.
Risks/study notes: keying by `(dev,sector)` omits write flag at summary time and can still miss/merge events if requests overlap; PID filtering occurs both at request capture and completion cleanup; average latency is derived from accumulated microseconds, so only interval-local state matters.
