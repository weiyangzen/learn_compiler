# Research: sources/bpf-next/tools/perf/tests/shell/stat+csv_summary.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat+csv_summary.sh`
Tiny focused test for `perf stat --summary` CSV-like interval output. It runs one interval with `--summary`, ensuring the summary line literally starts with `summary`, then reruns with `--no-csv-summary` and asserts no summary lines exist. Dependencies are `perf stat` interval mode and shell pipes. Integration role is a narrow regression check around summary-line formatting. Risk is pure output-text coupling.
