# Research: sources/bpf-next/tools/perf/arch/x86/tests/amd-ibs-period.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/amd-ibs-period.c`
**Purpose:** Large hardware-backed regression test suite for AMD IBS sample-period handling. **Key symbols/config:** exercises `ibs_fetch` and `ibs_op` PMUs using real `perf_event_open`, mmap ring buffers, and `ioctl(PERF_EVENT_IOC_PERIOD)`; key helpers are `dummy_workload_1/2`, ring-buffer readers, config/period/ioctl test tables, `ibs_*_test()` families, `get_perf_event_max_sample_rate()`, and `kernel_v6_15_or_newer()`. **Dependencies/integration:** depends on x86 AMD hardware, PMU discovery, `/proc/sys/kernel/perf_event_max_sample_rate`, `perf bench`, and the perf test harness; registered as an exclusive test. **Risks/study notes:** highly environment-sensitive and potentially slow/flaky; several result tables are mutated at runtime based on max sample rate; `kernel_v6_15_or_newer()` is visibly wrong for kernels like `7.x` because it requires `major >= 6 && minor >= 15` rather than proper lexicographic version comparison.
