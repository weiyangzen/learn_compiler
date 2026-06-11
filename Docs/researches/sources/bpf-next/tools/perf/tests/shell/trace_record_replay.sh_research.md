# Research: sources/bpf-next/tools/perf/tests/shell/trace_record_replay.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/trace_record_replay.sh`
Very small end-to-end test for `perf trace record` followed by replay. It records `sleep 1` into a temp file, then runs `perf trace -i <file>` and checks output contains `nanosleep`. Dependencies are `perf trace` record/replay support and root. Integration role is smoke coverage for saved-trace replay. Risk is intentionally minimal.
