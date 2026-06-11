# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/decode.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/decode.json`
Purpose: Zen 6 front-end/decode/dispatch event catalog.

Important symbols/configuration: structurally similar to Zen 5, but some names changed: `de_dis_ops_from_decoder.any_fp` / `any_int`, and `de_dispatch_stall_cycle_dynamic_tokens_part2.*` now expose individual integer scheduler token stalls (`int_sq0`..`int_sq5`) plus `ret_q` and `.all` instead of Zen 5’s ALU/AGEN/flush/RETQ mix.

Dependencies/integration: `amdzen6/pipeline.json` still depends on `de_no_dispatch_per_slot.*` and `de_src_op_disp.all`. The deeper stall counters support more detailed backend resource diagnosis.

Risks: there is visible naming inconsistency: the first part2 event is `de_disp_stall_cycles_dynamic_tokens_part1.int_phy_reg_file_rsrc_stall`, but the rest use `de_dispatch_stall_cycle...`; consumers relying on exact prefixes need care. Cross-generation tooling cannot assume Zen 5 and Zen 6 subevent names match.

Study notes: compare this file side-by-side with Zen 5 to see what AMD reclassified as dispatch bottlenecks in Zen 6.
