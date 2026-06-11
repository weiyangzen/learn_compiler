# Research: sources/bpf-next/tools/perf/util/tsc.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tsc.c`
Handles perf time <-> TSC conversion, reading conversion parameters from `perf_event_mmap_page`, synthesizing `PERF_RECORD_TIME_CONV`, and formatting that record for dumps. Important functions are `perf_time_to_tsc`, `tsc_to_perf_time`, `perf_read_tsc_conversion`, `perf_event__synth_time_conv`, and `perf_event__fprintf_time_conv`. Dependencies are perf mmap-page ABI fields, memory barriers, synthetic event emission, and optional arch `rdtsc()`. Risks are ABI-version sensitivity and the retry loop around the mmap-page sequence lock.
