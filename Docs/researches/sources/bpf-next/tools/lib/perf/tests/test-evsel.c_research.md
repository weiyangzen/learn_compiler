# Research: sources/bpf-next/tools/lib/perf/tests/test-evsel.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/tests/test-evsel.c`
Per-event tests covering CPU/thread counting, delayed enable, mmap metadata access for userspace RDPMC-style reads, and permutations of `read_format` in single and grouped cases. Integration depends on hardware/software PMU support and direct internal `leader` manipulation from `internal/evsel.h`; risk is high environment dependence, especially for `cap_user_rdpmc`, aarch64 `config1`, and older kernels where some read formats are skipped.
