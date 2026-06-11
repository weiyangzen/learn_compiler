# Research: sources/bpf-next/tools/perf/tests/shell/lib/coresight.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/coresight.sh`
- Purpose: shared helper library for CoreSight shell tests.
- Important symbols/config: sets `PERFRECOPT="-m ,16M -e cs_etm//u"`, locates workload binary, skips if `cs_etm` PMU is unavailable, and provides `perf_dump_aux_verify()` and `perf_dump_aux_tid_verify()` based on `perf report --dump`.
- Dependencies/integration: central dependency of all CoreSight shell wrappers.
- Risks/study notes: explicitly assumes ETMv4/ETF-like packet names (`I_ATOM_F`, `I_ASYNC`, `I_TRACE_INFO`) and uses rough packet-count thresholds because trace loss is expected.
