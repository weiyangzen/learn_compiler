# Research: sources/bpf-next/tools/perf/tests/perf-record.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/perf-record.c`
- Purpose: end-to-end test for recording `PERF_RECORD_*` metadata events and parsing their `perf_sample` fields.
- Important symbols/config: `sched__get_first_possible_cpu()` constrains workload affinity to a single CPU; `test__PERF_RECORD()` builds an `evlist`, prepares a `sleep 1` workload, enables `CPU/TID/TIME` sample bits, mmaps buffers, reads events, parses samples, and validates monotonic time, expected CPU/PID/TID, and presence of `COMM`, `MMAP/MMAP2`, `EXIT`, `libc`, `ld`, and `[vdso]`.
- Dependencies/integration: heavy integration across `record.h`, `evlist.h`, `evsel.h`, `util/mmap.h`, `perf/mmap.h`, `util/sample.h`, and CPU map helpers.
- Risks/study notes: environment-sensitive by design. It assumes certain loader/library MMAPs appear and that the workload can be pinned/opened; failures may come from permissions (`-EACCES` becomes `TEST_SKIP`), distro-specific executable naming, or parser regressions.
