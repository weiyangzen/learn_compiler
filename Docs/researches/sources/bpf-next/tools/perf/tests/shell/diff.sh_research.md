# Research: sources/bpf-next/tools/perf/tests/shell/diff.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/diff.sh`
- Purpose: basic smoke test for `perf diff` across two and three input files.
- Important symbols/config: records `perf test -w thloop`, confirms `perf report` sees symbol `test_loop`, then requires `perf diff` output to include that symbol.
- Dependencies/integration: uses `lib/perf_has_symbol.sh` to skip if the workload symbol is unavailable.
- Risks/study notes: validates command path and symbol preservation, not diff accuracy.
