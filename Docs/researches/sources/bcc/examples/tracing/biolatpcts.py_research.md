# Research: sources/bcc/examples/tracing/biolatpcts.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/biolatpcts.py`
- Purpose: block I/O latency percentile example using three nested percpu bucket arrays with progressively finer granularity.
- Key symbols/config: raw tracepoint `block_rq_complete`, arrays `lat_100ms`, `lat_1ms`, `lat_10us`, and Python `calc_lat_pct()` that reconstructs p50/p75/p90/p99 from interval deltas.
- Integration/risk/study notes: useful study piece for multi-resolution histograms; relies on `rq->io_start_time_ns` availability and ignores request classification.
