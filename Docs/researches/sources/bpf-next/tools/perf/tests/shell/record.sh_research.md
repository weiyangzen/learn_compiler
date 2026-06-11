# Research: sources/bpf-next/tools/perf/tests/shell/record.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record.sh`
Broad `perf record` functional suite covering per-thread, register capture, system-wide/workload modes, branch counters, cgroup and uid sampling, leader/topdown grouping, precise sampling, callgraphs, and `ratio-to-prev`. Important configuration includes raising soft FD limits for `--threads=cpu`, using workloads from `perf test -w`, and reusing `waiting.sh` helpers for background thread sync. Dependencies span PMU features, sysfs PMU capability files, `bc`, branch-stack workloads, and many optional perf features. Integration role is one of the main high-level CLI regression suites for recording semantics. Risks/study notes: many subtests infer correctness from `grep`/string matches; portability is intentionally conditional via skips and architecture branches.
