# Research: sources/bpf-next/tools/perf/tests/shell/perf-report-hierarchy.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/perf-report-hierarchy.sh`
Minimal smoke test for `perf report --hierarchy`. It records `uname` into a temp directory and checks only that `perf report --hierarchy` completes successfully. Dependencies are `perf record/report` and writable `/tmp`. Integration role is basic coverage that the hierarchy presentation path does not fail on a simple sample file. Study note: cleanup defensively verifies the temp-dir prefix before recursive deletion.
