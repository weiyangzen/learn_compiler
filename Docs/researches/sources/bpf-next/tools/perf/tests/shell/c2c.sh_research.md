# Research: sources/bpf-next/tools/perf/tests/shell/c2c.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/c2c.sh`
- Purpose: smoke test for `perf c2c` record/report flows.
- Important symbols/config: first checks whether `perf c2c record` works at all, then records `perf test -w datasym 1`, verifies `perf c2c report --stdio` and `-N` run without failure.
- Dependencies/integration: requires hardware/kernel support for c2c events.
- Risks/study notes: minimal semantic validation; mainly a command-availability and no-crash test.
