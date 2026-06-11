# Research: sources/bcc/tools/dbstat.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/dbstat.py`
Purpose: interval histogram of MySQL/PostgreSQL query latencies using USDT `query__start/query__done`.
Important symbols/config: simple `temp` timestamp map plus global `latency` histogram; threshold filter is injected in nanoseconds but histogram is scaled to us or ms for display.
Dependencies/integration: resolves target PIDs via `pidof` if unspecified, enables USDT probes per PID, and prints histograms periodically.
Risks/study notes: no per-process breakdown, only combined latency distribution; relies entirely on database binaries exposing expected USDT probes; threshold filtering happens before scaling, so displayed buckets reflect only post-filter events.
