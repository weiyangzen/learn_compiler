# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-infracfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-infracfg.c`
- Purpose: MT6795 infra-domain driver exposing CPU muxes, infra gates, and reset lines from `infracfg`.
- Important symbols/config: `cpu_muxes[]` selects CA53 cluster sources; `infra_gates[]` gates infra consumers; `clk_rst_desc` maps sparse reset IDs to bank/bit positions using `infra_ao_idx_map`.
- Dependencies/integration: Uses `clk-cpumux.h`, `clk-gate.h`, `clk-mtk.h`, and `reset.h`; IDs come from both clock and reset DT bindings. Probe maps registers, registers reset controller, gates, cpumuxes, then publishes an OF provider.
- Risks: Parent names like `"cpum_ck"` and `"mem_sel"` must exist in other providers; missing upstream clocks will defer or fail consumers. Reset mapping is sparse, so wrong index values would break unrelated reset consumers.
- Study notes: Good file for understanding MTK reset-controller integration alongside clocks; unlike simple gate-only drivers, it combines both services.
