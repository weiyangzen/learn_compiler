# Research: sources/bcc/tests/python/test_trace3.c

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_trace3.c`
- Purpose: block-I/O latency tracker using request pointer keys and a manually computed quasi-log histogram.
- Important symbols/configuration: maps `requests` and `latency`; helpers `log2()` / `log2l()`; probes `probe_blk_start_request` and `probe_blk_update_request`; slot formula compresses a wide latency range into `SLOTS=100`.
- Dependencies: `<linux/ptrace.h>`, `<linux/blkdev.h>`.
- Integration role: demonstrates a more manual histogram strategy than `BPF_HISTOGRAM`, and serves as fixture for `test_trace3.py`.
- Risks: depends on specific block-layer probes and request field names. Uses manual pointer-keyed correlation with potential missed-entry drops.
- Study notes: good example of pre-helper histogram bucketing math in BCC C code.
