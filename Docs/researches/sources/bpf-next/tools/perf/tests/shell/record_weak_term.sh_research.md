# Research: sources/bpf-next/tools/perf/tests/shell/record_weak_term.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record_weak_term.sh`
Regression test that command-line period terms override weak/default periods from sysfs or built-in JSON event descriptions. It uses `perf list --json` plus a small inline Python script to find the first event whose `Encoding` contains `period=`, then checks verbose `perf record -c 1000 -vv` output for the overridden sample period. Dependencies are JSON list output and Python. Integration role is parser/config precedence coverage for event terms. Risk: relies on verbose-output formatting and availability of at least one such event.
