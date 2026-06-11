# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/memory-controller.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/memory-controller.json`
Purpose: Zen 6 UMC PMU definitions for command traffic and bus occupancy.

Important symbols/configuration: same small schema as Zen 5: `umc_mem_clk`, `umc_act_cmd.*`, `umc_pchg_cmd.*`, `umc_cas_cmd.*`, and `umc_data_slot_clks.*`, all with `PerPkg: "1"` and `Unit: "UMCPMC"`.

Dependencies/integration: provides the same raw controller counters a recommended metric file would use for utilization, CAS ratios, and bandwidth estimation.

Risks: because this file mirrors Zen 5 almost exactly, copy-forward formula errors are more likely than schema errors; the danger is assuming derived metric files were updated consistently elsewhere.

Study notes: treat it as a stable hardware-counter ABI across the two generations in this subset.
