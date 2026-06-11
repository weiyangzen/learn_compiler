# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/other.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/other.json`
- Purpose: Zen 4 front-end and dispatch-stall table for op source, queue emptiness, token stalls, and unused dispatch-slot accounting.
- Important symbols/config: `resyncs_or_nc_redirects`, `de_op_queue_empty`, `de_src_op_disp.*`, `de_dis_ops_from_decoder*`, `de_dis_dispatch_token_stalls1/2.*`, and `de_no_dispatch_per_slot.*`.
- Dependencies/integration/risks: `pipeline.json` is built directly on these counters plus `core.json` and `branch.json`; there is visible naming inconsistency between `de_dis_ops_from_decoder.any_fp_dispatch` and `de_dis_ops_from_decoder.disp_op_type.any_integer_dispatch`, so consumers should not over-assume strict naming regularity.
