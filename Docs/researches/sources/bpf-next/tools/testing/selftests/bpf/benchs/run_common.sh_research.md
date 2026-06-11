# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_common.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_common.sh`
- Purpose: shared shell formatting/parsing library for benchmark wrappers.
- Important symbols: `RUN_BENCH="sudo ./bench -w3 -d10 -a"`, output helpers (`header`, `subtitle`), regex extractors (`hits`, `drops`, `percentage`, `ops`, `local_storage`, `total`), and summarizers built on final-line parsing.
- Dependencies/integration: all sibling run scripts assume these regexes match the bench binary’s final summary format.
- Risks/study notes: parsing is fragile by design; any benchmark print-format change can silently break wrapper output.
