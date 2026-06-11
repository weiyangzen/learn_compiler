# Research: sources/bpf-next/tools/perf/tests/shell/sched.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/sched.sh`
End-to-end test for `perf sched` record/analysis commands. It requires root, launches two `perf test -w noploop` workloads pinned to CPU0, records scheduling events for one second, and then checks `latency`, `script`, `map`, and `timehist` outputs for `perf-noploop`. Dependencies are `taskset`, `/proc/$pid/status`, and `perf sched`. Integration role is smoke coverage that recorded scheduling data feeds multiple analysis frontends. Risk: correctness check is presence-only, not numeric.
