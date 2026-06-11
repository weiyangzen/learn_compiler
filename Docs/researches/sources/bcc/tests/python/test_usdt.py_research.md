# Research: sources/bcc/tests/python/test_usdt.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_usdt.py`
- Purpose: comprehensive USDT test with multiple probes, mixed scalar and pointer/string arguments, and perf-buffer event decoding.
- Important symbols/configuration: test app emits `FOLLY_SDT(test, probe_point_N, ...)`; BPF side uses `bpf_usdt_readarg()` and `bpf_usdt_readarg_p()` into five event structs.
- Dependencies: `bcc.BPF`, `USDT`, `gcc`, bundled `include/folly/tracing/StaticTracepoint.h`, `ctypes`, `subprocess`.
- Integration role: validates USDT enabling by PID, verifier-generated argument plumbing, and perf output delivery.
- Risks: relies on Folly static tracepoint headers being present in the test tree. Event validation only covers probes 1-3; probes 4-5 are printed, not asserted.
- Study notes: the paired app/BPF snippets are a strong template for user-space static tracing with mixed argument types.
