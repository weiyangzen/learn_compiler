# Research: sources/bpf-next/tools/perf/tests/shell/lib/perf_has_symbol.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_has_symbol.sh`
- Purpose: helper for skipping tests when perf test workloads/symbols were not built.
- Important symbols/config: `perf_has_symbol()` runs `perf test -vv -F "Symbols"` and greps for a symbol; `skip_test_missing_symbol()` exits `2` on absence.
- Dependencies/integration: reused by annotate/diff-style tests.
- Risks/study notes: depends on `perf test` verbose output format.
