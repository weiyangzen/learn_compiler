# Research: sources/bcc/examples/usdt_sample/scripts/lat_avg.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/scripts/lat_avg.py`
Purpose: traces operation start/end USDT probes and maintains a moving average latency per input string. It reuses `bpf_text_shared.c` and extends it with per-input aggregation logic.

Important symbols/configuration: `lat_hash` maps `hash_key_t{input[64]}` to `hash_leaf_t{sample_size,total,average}`; `trace_operation_end()` updates a bounded moving average using `MAX_SAMPLE_SIZE`. CLI options choose PID, interval, sample window, input prefix filter, verbosity, and whether to use the FOLLY probe namespace or the SDT namespace.

Dependencies/integration/risk/study notes: integration depends on `usdt_sample_lib1` exposing matching `operation_start`/`operation_end` or `_sdt` probe names and argument order. The average logic is approximate once the sample window is full, because it subtracts the current average rather than a true oldest sample.
