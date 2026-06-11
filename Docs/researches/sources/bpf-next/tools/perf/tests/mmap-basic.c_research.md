# Research: sources/bpf-next/tools/perf/tests/mmap-basic.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/mmap-basic.c`
- Purpose: contains two families of mmap-interface tests: sample decoding by `sample.id`, and direct user-space counter reads via rdpmc-like mmap pages.
- Key symbols: `test__basic_mmap()` opens syscall tracepoint events, mmaps the ring buffer, invokes random counts of `getsid/getppid/getpgid`, parses `PERF_RECORD_SAMPLE`, maps `sample.id` back with `evlist__id2evsel`, and verifies counts; `set_user_read()` toggles `/sys/.../rdpmc`; `test_stat_user_read()` validates `cap_user_rdpmc`, `index`, `pmc_width`, and monotonically growing counts for core PMUs.
- Dependencies/integration: touches low-level mmap APIs (`perf_mmap__read_event`, `perf_evsel__mmap_base`), PMU sysfs control, CPU affinity, and per-architecture support gates in the test case table.
- Risks/study notes: heavily environment- and privilege-dependent; it mutates PMU rdpmc state system-wide for each PMU and restores it best-effort, so failures could leave transient side effects.
