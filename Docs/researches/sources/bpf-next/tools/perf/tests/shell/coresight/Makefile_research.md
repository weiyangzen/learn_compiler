# Research: sources/bpf-next/tools/perf/tests/shell/coresight/Makefile

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/Makefile`
- Purpose: top-level recursive build/install/clean driver for CoreSight shell-test workloads.
- Important symbols/config: `SUBDIRS` lists `asm_pure_loop`, `memcpy_thread`, `thread_loop`, `unroll_loop_thread`; includes standard perf make fragments.
- Dependencies/integration: plugs CoreSight workload binaries into the perf test build/install flow.
- Risks/study notes: actual binary production is delegated and often gated by `CORESIGHT` and `ARCH=arm64` in subdirs.
