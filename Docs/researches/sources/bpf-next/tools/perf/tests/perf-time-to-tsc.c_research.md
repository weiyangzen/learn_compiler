# Research: sources/bpf-next/tools/perf/tests/perf-time-to-tsc.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/perf-time-to-tsc.c`
- Purpose: validates conversion consistency between perf time and TSC-like counters.
- Important symbols/config: `TSC_IS_SUPPORTED` gates by arch; `test__perf_time_to_tsc()` records `cpu-cycles:u` for the current process, enables `COMM` records, reads TSC conversion from the mmap page with `perf_read_tsc_conversion()`, changes process name twice around `rdtsc()`, then checks the converted times and TSC values preserve event ordering.
- Dependencies/integration: uses libperf maps (`perf_cpu_map`, `perf_thread_map`), `parse_event()`, `evlist__mmap()`, `tsc_to_perf_time()`, and `perf_time_to_tsc()`.
- Risks/study notes: kernel support is optional (`-EOPNOTSUPP` skips). Ordering assertions are narrow but deliberate: this catches broken conversion math or bad timestamp extraction.
