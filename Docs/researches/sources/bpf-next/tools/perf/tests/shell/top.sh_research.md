# Research: sources/bpf-next/tools/perf/tests/shell/top.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/top.sh`
Basic automated `perf top --stdio` test. It starts a spinning `thloop` workload, runs `perf top` for five seconds via `timeout` with stdin kept open by `sleep 10 |`, then checks for a percentage and the `test_loop` symbol in the log. Dependencies are `timeout`, `perf top --stdio`, and the test workload. Integration role is smoke coverage for non-interactive top mode. Risk: timing-sensitive and susceptible to low-sample environments.
