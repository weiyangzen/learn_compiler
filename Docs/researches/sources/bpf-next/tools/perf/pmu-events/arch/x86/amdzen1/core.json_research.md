# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/core.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/core.json`
Core Zen 1 retire/branch/divider/IBS catalog. Important symbols are retired instruction/uop/branch families (`ex_ret_*`), FP/MMX/x87 retired instruction classifiers (`ex_ret_mmx_fp_instr.*`), divide activity (`ex_div_*`), IBS tagging counters, and fused retired branch instructions. It integrates as the main denominator/control-flow source for `recommended.json`, especially `branch_misprediction_ratio`. Risks: some events count retired instructions while others count speculative or per-cycle activity; descriptions note variable increments per cycle, which matters for interpretation. Study notes: the `PublicDescription` fields are especially useful for distinguishing “retired branch mispredicts” from rarer resync events.
