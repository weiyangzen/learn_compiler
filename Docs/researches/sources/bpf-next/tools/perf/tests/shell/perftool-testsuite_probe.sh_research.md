# Research: sources/bpf-next/tools/perf/tests/shell/perftool-testsuite_probe.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/perftool-testsuite_probe.sh`
Driver script for the `base_probe` shell mini-testsuite. It requires root, changes into `base_probe`, creates `PERFSUITE_RUN_DIR`, executes every executable `setup.sh`/`test_*`, accumulates statuses, and optionally preserves logs via `PERFTEST_KEEP_LOGS`. Dependencies are executable testcase scripts under `base_probe`. Integration role is suite orchestration, not test logic. Risk is simplistic status aggregation: per-test nonzero exits are summed, then collapsed to a final `1`.
