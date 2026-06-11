# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/core.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/core.json`
- Purpose: Zen 3 execution-core retirement and branch/divider/IBS table; this is the main source for non-memory architectural progress counters.
- Important symbols/config: the `ex_ret_*` family dominates, especially `ex_ret_instr`, `ex_ret_brn*`, `ex_ret_cond`, `ex_div_*`, `ex_tagged_ibs_ops.*`, and `ex_ret_fused_instr`; `PublicDescription` fields carry extra semantic detail beyond the short descriptions.
- Dependencies/integration/risks: `recommended.json` uses these for branch misprediction and macro-op retirement views; `ex_ret_ops` is explicitly marked legacy in favor of `macro_ops_retired`, and branch counters split all/taken/indirect/far paths, so denominator choice matters.
