# Research: sources/bpf-next/tools/perf/trace/beauty/sched_policy.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/sched_policy.c`
Pretty-printer for scheduler policy arguments that splits base policy from modifier bits using `SCHED_POLICY_MASK`, recognizes `SCHED_RESET_ON_FORK`, and falls back to raw hex for unknown values. The code avoids a string array because socket-style arch ABI variation is noted elsewhere; risk is that future policy numbers beyond the local `policies[]` list render numerically until updated.
