# Research: sources/bcc/tests/python/test_array.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_array.py`
- Purpose: Python binding tests for array maps and perf buffers.
- Important symbols/config: uses `BPF_ARRAY`, `BPF_PERF_OUTPUT`, Python table indexing with ctypes/native ints, `open_perf_buffer`, `perf_buffer_poll`, `get_online_cpus`.
- Dependencies: `bcc.BPF`, `ctypes`, `subprocess`, `taskset`, sleep syscalls in probed commands.
- Integration role: validates Pythonic map access, negative indexing semantics for arrays, and per-CPU perf-buffer event delivery.
- Risks/study notes: perf-buffer tests are timing-sensitive and depend on syscall naming/availability (`nanosleep`, `clock_nanosleep`).
