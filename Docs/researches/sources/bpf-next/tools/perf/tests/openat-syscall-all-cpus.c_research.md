# Research: sources/bpf-next/tools/perf/tests/openat-syscall-all-cpus.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/openat-syscall-all-cpus.c`
- Purpose: verifies a tracepoint event opened on all online CPUs counts per-CPU `openat` syscalls correctly.
- Key symbols: opens `syscalls:sys_enter_openat`, iterates online CPUs, pins the process to each CPU, performs `nr_openat_calls + idx` opens, then uses `evsel__read_on_cpu` and `perf_counts()` to validate per-CPU values.
- Dependencies/integration: exercises tracepoint opening across `perf_cpu_map`, affinity control, and per-CPU counter reads.
- Risks/study notes: skips CPUs beyond `CPU_SETSIZE`; because the process is retargeted repeatedly, scheduler/permission issues or partial affinity failures can invalidate the test.
