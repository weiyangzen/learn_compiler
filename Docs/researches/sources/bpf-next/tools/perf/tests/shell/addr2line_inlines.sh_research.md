# Research: sources/bpf-next/tools/perf/tests/shell/addr2line_inlines.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/addr2line_inlines.sh`
- Purpose: shell smoke test for inline frame resolution in `perf script`.
- Important symbols/config: records `perf test -w inlineloop 1` with `--call-graph fp`, `dwarf`, and `lbr`; checks `--fields +srcline` output for an inlined line in the 20s and a non-inlined parent in the 30s.
- Dependencies/integration: uses `perf record`, `perf script`, and hardware LBR capability files for gating.
- Risks/study notes: line-number expectations are source-layout-sensitive and will drift if the workload source changes.
