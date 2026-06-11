# Research: sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread_16k_10.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread_16k_10.sh`
- Purpose: runs `memcpy_thread` with a fixed parameter set and validates AUX trace content.
- Important symbols/config: `ARGS="16 10 1"` and `perf_dump_aux_verify "$DATA" 10 10 10`.
- Dependencies/integration: wrapper over `lib/coresight.sh` and the workload binary.
- Risks/study notes: mainly a reproducible canned scenario for the general CoreSight verifier.
