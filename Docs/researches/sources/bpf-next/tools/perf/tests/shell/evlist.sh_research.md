# Research: sources/bpf-next/tools/perf/tests/shell/evlist.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/evlist.sh`
- Purpose: smoke tests for the `perf evlist` subcommand.
- Important symbols/config: validates simple listing of `cpu-clock`, grouped listing for `{cpu-clock,task-clock}` with `-g`, and verbose config display with `-v`.
- Dependencies/integration: depends on successful `perf record` output generation.
- Risks/study notes: the group test tolerates record failure by effectively skipping that subcase.
