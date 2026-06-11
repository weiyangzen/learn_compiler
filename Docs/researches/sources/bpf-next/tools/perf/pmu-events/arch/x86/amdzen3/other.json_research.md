# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/other.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/other.json`
- Purpose: Zen 3 front-end/dispatch stall table for op-queue empty state and token/resource bottlenecks.
- Important symbols/config: `de_dis_uop_queue_empty_di0`, `de_dis_cops_from_decoder.disp_op_type.*`, and the `de_dis_dispatch_token_stalls1/2.*` families.
- Dependencies/integration/risks: `recommended.json` uses decoder dispatch counters for `macro_ops_dispatched`; the table is intentionally low-level, so study value comes from pairing it with retirement counters to separate front-end starvation from back-end token pressure.
