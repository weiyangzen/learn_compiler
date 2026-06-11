# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/core.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/core.json`
- Purpose: Zen 4 core baseline for retired instructions/ops, divider activity, no-retire reasons, microcode retirement, and a few architectural load/store events.
- Important symbols/config: `ex_ret_instr`, `ex_ret_ops`, `ex_no_retire.*`, `ls_not_halted_cyc`, `ls_not_halted_p0_cyc.p0_freq_cyc`, `ex_ret_ucode_instr/ops`, `ex_tagged_ibs_ops.*`, and `ex_ret_fused_instr`.
- Dependencies/integration/risks: `pipeline.json` depends on this file for dispatch-slot denominators and no-retire breakdowns; `ex_no_retire.load_not_complete` uses `UMask 0xa2`, which is clearly a vendor composite rather than a simple one-bit selector.
