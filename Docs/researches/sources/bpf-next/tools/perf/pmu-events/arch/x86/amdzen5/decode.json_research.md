# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/decode.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/decode.json`
Purpose: Zen 5 front-end/decode/dispatch event table, centered on op source selection and dispatch stall attribution.

Important symbols/configuration: `de_src_op_disp.*` splits dispatched ops by x86 decoder vs op cache; `de_dis_ops_from_decoder.*` splits decoder output toward FP vs integer units; `de_dispatch_stall_cycle_dynamic_tokens_part1/part2.*` attribute dispatch stalls to PRF, load/store queue, taken-branch buffer, FP scheduler, ALU/AGEN tokens, execution flush recovery, and retire queue pressure; `de_no_dispatch_per_slot.*` counts unused dispatch slots rather than cycles.

Dependencies/integration: `pipeline.json` depends heavily on `de_no_dispatch_per_slot.*` and `de_src_op_disp.all` for top-down style metrics. Event naming is part of the public metric ABI.

Risks: some events count cycles while others count slots; confusing them would distort ratios. Part1/part2 split means consumers must know which stall families are mutually exclusive vs additive. Naming is verbose but precise; renames would break metric expressions.

Study notes: the highest-value events here are `de_src_op_disp.all` and `de_no_dispatch_per_slot.*`, because they anchor the derived pipeline metrics.
