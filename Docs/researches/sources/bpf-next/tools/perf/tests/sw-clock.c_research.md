# Research: sources/bpf-next/tools/perf/tests/sw-clock.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/sw-clock.c`
Low-level sampling test for software clock events (`cpu-clock`, `task-clock`) in frequency mode. `__test__sw_clock_freq` opens a software event with `.freq=1` and `sample_freq=500`, mmaps samples, sums `PERF_SAMPLE_PERIOD`, and fails if every sample period is `1`, which would indicate broken freq→period conversion. Dependencies are evlist/evsel abstractions, mmap reading, and sample parsing. Integration role is regression coverage for kernel/userspace handling of software-event sampling periods. Study note: the test is intentionally statistical, using a long busy loop to accumulate samples.
