# Research: sources/bpf-next/tools/perf/tests/shell/base_report/setup.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_report/setup.sh`
- Purpose: fixture-generation script for `perf report` shell tests.
- Important symbols/config: records a standard `perf.data` using `cpu-clock` and a latency-enabled `perf.data.1` using `--latency` on a parallel shell workload.
- Dependencies/integration: shared report-test environment, regex checkers, and `CURRENT_TEST_DIR`.
- Risks/study notes: later report tests assume these exact files exist and were created successfully.
