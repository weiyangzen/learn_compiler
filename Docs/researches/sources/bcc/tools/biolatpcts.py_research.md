# Research: sources/bcc/tools/biolatpcts.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/biolatpcts.py`
- Purpose: monitors block-device latency percentiles using three percpu arrays with different bucket granularities.
- Important symbols/configuration: raw tracepoint `block_rq_complete`; arrays `rwdf_100ms`, `rwdf_1ms`, `rwdf_10us`; `calc_lat_pct()` reconstructs percentiles from hierarchical buckets; `--which` chooses `alloc_time_ns`, `start_time_ns`, or `io_start_time_ns`.
- Dependencies: `bcc.BPF`, `threading.Event`, `signal`, `os.stat` for device resolution.
- Integration role: higher-level percentile tool built on custom histogram math rather than `BPF_HISTOGRAM`.
- Risks: relies on request timestamp fields existing on the running kernel. Percentile reconstruction is approximate by bucket midpoint, not exact.
- Study notes: notable for its signal-driven reporting model: `SIGUSR1/2` can trigger snapshots without or with counter reset.
