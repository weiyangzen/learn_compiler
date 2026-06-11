# Research: sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop.sh`
- Purpose: records a deterministic assembly-only workload under CoreSight tracing and sanity-checks AUX output.
- Important symbols/config: sources `lib/coresight.sh`, records `$BIN` with `cs_etm//u`, then calls `perf_dump_aux_verify "$DATA" 10 10 10`.
- Dependencies/integration: depends on the built `asm_pure_loop` binary and CoreSight helper library.
- Risks/study notes: packet-count thresholds are intentionally low to tolerate trace loss.
