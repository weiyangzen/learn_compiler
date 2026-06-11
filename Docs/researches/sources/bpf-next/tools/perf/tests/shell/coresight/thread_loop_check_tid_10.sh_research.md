# Research: sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop_check_tid_10.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop_check_tid_10.sh`
- Purpose: verifies that 10 worker thread IDs appear in CoreSight AUX metadata.
- Important symbols/config: runs `SHOW_TID=1 perf record -s ... thread_loop 10 1`, captures stdout, then calls `perf_dump_aux_tid_verify`.
- Dependencies/integration: depends on `thread_loop` printing decimal TIDs and the helper mapping them against `CID=`/`VMID=` dump entries.
- Risks/study notes: good example of cross-checking workload stdout against decoded trace metadata.
