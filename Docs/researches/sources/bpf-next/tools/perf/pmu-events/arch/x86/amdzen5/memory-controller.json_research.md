# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/memory-controller.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/memory-controller.json`
Purpose: Zen 5 integrated memory controller PMU definitions for command counts and data-bus occupancy.

Important symbols/configuration: all events are `PerPkg: "1"` and `Unit: "UMCPMC"`. Command families are `umc_act_cmd.*`, `umc_pchg_cmd.*`, and `umc_cas_cmd.*`, each split into `.all`, `.rd`, and `.wr` variants via `RdWrMask`. `umc_mem_clk` is the time base; `umc_data_slot_clks.*` reports data-bus utilization.

Dependencies/integration: `recommended.json` derives utilization, command rates, read/write ratios, and estimated bandwidth from these counters.

Risks: bandwidth metrics downstream assume 64 bytes per CAS command. That assumption is encoded in formulas, not here, so changes must stay synchronized across files. `PerPkg` means aggregation semantics differ from per-core PMUs.

Study notes: this file is small but important because it supplies both numerator and denominator counters for controller-level metrics.
