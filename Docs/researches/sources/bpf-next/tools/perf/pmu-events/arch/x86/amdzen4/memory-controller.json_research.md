# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/memory-controller.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/memory-controller.json`
- Purpose: Zen 4 UMC PMU table for memory clock cycles, ACTIVATE/PRECHARGE/CAS commands, and data bus busy clocks.
- Important symbols/config: `umc_mem_clk`, `umc_act_cmd.*`, `umc_pchg_cmd.*`, `umc_cas_cmd.*`, and `umc_data_slot_clks.*`; `RdWrMask` selects read/write/all variants and `Unit: UMCPMC` marks these as memory-controller counters.
- Dependencies/integration/risks: `recommended.json` uses these for bus utilization, CAS ratios, and bandwidth estimates; the study note is that these formulas assume controller-level timing and 64-byte transfer granularity, not core-retirement semantics.
