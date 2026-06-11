# Research: sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread/Makefile

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread/Makefile`
- Purpose: builds/install the `memcpy_thread` workload.
- Important symbols/config: arm64/CoreSight-gated `$(CC) $(BIN).c -o $(BIN) -pthread`.
- Dependencies/integration: part of CoreSight workload set.
- Risks/study notes: no logic beyond build gating.
