# Research: sources/bpf-next/tools/perf/tests/shell/timechart.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/timechart.sh`
Smoke test for `perf timechart`. It first requires `libtraceevent`, records a minimal timechart workload with `perf timechart record`, generates an SVG with `perf timechart`, and checks the output file exists, is non-empty, and contains `svg`. Dependencies are timechart tracepoint support and system capabilities for recording. Integration role is basic end-to-end validation for timechart generation. Risk: purely superficial SVG detection.
