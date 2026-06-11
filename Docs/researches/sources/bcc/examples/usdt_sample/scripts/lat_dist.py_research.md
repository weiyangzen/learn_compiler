# Research: sources/bcc/examples/usdt_sample/scripts/lat_dist.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/scripts/lat_dist.py`
Purpose: latency distribution tracer for the same sample operation, keyed by input string and log2 microsecond bucket. It prints histogram snapshots on a timer.

Important symbols/configuration: `dist_key_t` combines `input[64]` with `slot`; `BPF_HISTOGRAM(dist, struct dist_key_t)` stores counts. `trace_operation_end()` looks up `start_hash`, computes `duration / 1000`, sets `slot = bpf_log2l(...)`, deletes the start record, and increments `dist`.

Dependencies/integration/risk/study notes: this shares the same generated BPF start side and USDT probe-name switching as `lat_avg.py`. Unlike many BCC histogram examples, the histogram key includes a string field, so per-input cardinality can grow quickly.
