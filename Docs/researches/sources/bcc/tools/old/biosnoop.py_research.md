# Research: sources/bcc/tools/old/biosnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/biosnoop.py`
Purpose: early block-I/O snooper that correlates request start/completion with issuing PID/comm and prints latency. Important symbols: maps `start` and `infobyreq`, probes `blk_account_io_start`, `blk_start_request`, `blk_mq_start_request`, and `blk_account_io_done`; two-stage `bpf_trace_printk` output encodes metadata then completion. Dependencies/integration: depends on `struct request` layout (`__data_len`, `__sector`, `rq_disk->disk_name`) and old block-layer probe points. Risks/study notes: multi-line trace-print protocol is fragile if lines interleave; request-layout and function names are kernel-version-sensitive; missed start entries silently drop events.
