# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/core.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/core.json`
Zen 2 core retire/divide/IBS set. Important symbols mirror Zen 1 (`ex_ret_*`, `ex_div_*`, `ex_tagged_ibs_ops.*`) but add `ex_ret_cond_misp`, giving a direct retired conditional-branch mispredict counter. It integrates as the control-flow and denominator source for Zen 2 metrics. Risks: descriptions again note variable events-per-cycle, so rates need normalization; also, the extra conditional-mispredict event may tempt generation-specific formulas. Study notes: this file is close to Zen 1, making diffs especially useful when researching generation-to-generation counter evolution.
