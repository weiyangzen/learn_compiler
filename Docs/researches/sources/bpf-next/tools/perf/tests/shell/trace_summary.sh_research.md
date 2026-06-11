# Research: sources/bpf-next/tools/perf/tests/shell/trace_summary.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/trace_summary.sh`
Coverage for `perf trace` summary modes. It runs `perf trace` with `-s`, `-S`, different `--summary-mode` values, system-wide modes with and without `--bpf-summary`, and checks that output contains three syscall summary lines matching a generic percent regex. Dependencies are trace summary support and optional BPF summary support via `perf check feature -q bpf`. Integration role is UX/path coverage for summary reporting modes. Risk: relies on `true` producing enough open/read/close activity to populate summaries.
