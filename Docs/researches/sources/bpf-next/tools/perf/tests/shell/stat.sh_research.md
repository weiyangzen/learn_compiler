# Research: sources/bpf-next/tools/perf/tests/shell/stat.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat.sh`
Broad CLI suite for `perf stat`, covering default/null modes, offline CPU errors, pipe-mode record/report/script, weak groups, topdown grouping semantics, `--cputype`, hybrid defaults, CPU selection, `-A`, detail levels, repeats, and PID attachment. Key helpers include `find_offline_cpu` and a large `test_topdown_groups` matrix. Dependencies span PMU/sysfs discovery, hybrid platforms, output-text expectations, and many parser behaviors. Integration role is the main shell regression suite for `perf stat` command semantics. Risks/study notes: many assertions are based on grepping stderr/stdout; some branches intentionally treat unsupported events as skips.
