# Research: sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop_check_tid_2.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop_check_tid_2.sh`
- Purpose: same TID/AUX correlation test as above, but with a smaller thread count and longer loop count.
- Important symbols/config: `ARGS="2 20"`.
- Dependencies/integration: same CoreSight helper path.
- Risks/study notes: likely meant to cover a less concurrent but longer-lived tracing scenario.
