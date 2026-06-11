# Research: sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread_10.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread_10.sh`
- Purpose: fixed-parameter CoreSight run for `unroll_loop_thread`.
- Important symbols/config: records 10 threads and sanity-checks AUX packet counts with `perf_dump_aux_verify`.
- Dependencies/integration: standard CoreSight wrapper pattern.
- Risks/study notes: another canned trace workload rather than a semantic validator.
