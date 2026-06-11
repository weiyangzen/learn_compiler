# Research: sources/bcc/examples/tracing/trace_perf_output.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/trace_perf_output.py`
Purpose: demonstrates perf-buffer event delivery instead of trace pipe text, while also checking a BPF-side counter against the number of callbacks received. It traces `clone` syscalls and emits a tiny `{ts, magic}` struct.

Important symbols/configuration: C defines `BPF_PERF_OUTPUT(events)` and `BPF_ARRAY(counters, u64, 10)`; `do_sys_clone()` submits data and increments `counters[0]` with `lock_xadd`. Python `cb()` decodes a matching `ctypes.Structure`, and `atexit` prints kernel/user counts.

Dependencies/integration/risk/study notes: this is the cleanest example here of a structured event ABI between eBPF and Python. It still contains a fallback `bpf_trace_printk` on submit failure, which is helpful for debugging backpressure or buffer issues.
