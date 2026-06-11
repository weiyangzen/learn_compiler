# Research: sources/bpf-next/tools/perf/tests/shell/record_lbr.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record_lbr.sh`
Tests LBR capture quality across multiple branch-filter modes, with sequential and parallel execution. `lbr_callgraph_test` checks `--call-graph lbr`; `lbr_test` verifies sample presence, branch-stack presence, and empty-stack ratio thresholds using `perf report -D`; `parallel_lbr_test` forks isolated child tests. Dependencies are x86-like CPU branch capability files, `perf test -w thloop`, and system-wide permission gating via `perf_event_paranoid`. Integration role is stress and correctness coverage for LBR sampling and stitched reporting. Risks/study notes: threshold-based heuristics tolerate some empty branch stacks; parallel subtests redefine global temp paths inside subshells.
