# Research: sources/bcc/tests/python/test_perf_event.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_perf_event.py`
- Purpose: tests `BPF_PERF_ARRAY` integration with hardware perf counters.
- Important symbols/configuration: `cnt1.perf_read(CUR_CPU_IDENTIFIER)`, histogram `dist`, and `open_perf_event(PerfType.HARDWARE, PerfHWConfig.CPU_CYCLES, pid=mypid)`.
- Dependencies: `bcc`, `ctypes`, `multiprocessing`, `os`; PMU support required.
- Integration role: covers the path where eBPF reads a perf event fd through a perf array map and user space wires that map to hardware counters.
- Risks: hardware events are often unavailable in VMs/containers; only `errno == 2` is explicitly translated to skip.
- Study notes: the BPF program snapshots counter values on syscall entry/exit and histograms deltas, showing the canonical perf-array usage pattern.
