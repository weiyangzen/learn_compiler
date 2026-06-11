# Research: sources/bpf-next/drivers/clk/sprd/sc9863a-clk.c

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/sc9863a-clk.c`
- Purpose: Unisoc SC9863A clock topology, split across PMU gates, analog PLL islands, AON/AP/MM domains, and AP/AON gate banks using the shared SPRD clock framework.
- Important symbols/config: PLL-gate macros like `SPRD_PLL_SC_GATE_CLK_FW_NAME`; multiple descriptor groups (`sc9863a_pmu_gate_desc`, `*_pll_desc`, `*_aon_clk_desc`, `*_gate_desc`); OF match table `sprd_sc9863a_clk_ids`; `sc9863a_clk_probe()`.
- Dependencies: same shared SPRD helper stack as SC9860, plus DT bindings from `sprd,sc9863a-clk.h`; this file leans heavily on `_DATA` macros and `struct clk_parent_data` for local-`hw` parent references.
- Integration role: models the SoC as many independently probed clock controllers, with some controllers exporting roots and others exporting mux/div/gate consumers that reference those roots through `clk_parent_data` or firmware names.
- Risks: several visible inconsistencies deserve scrutiny: derived clocks named `dpll1_*` are instantiated from `&dpll0.common.hw`; corresponding onecell indices are named `CLK_DPLL0_*`; `[CLK_GNU_EB] = &gpu_eb.common.hw` looks like a likely typo in either binding or use; the file depends heavily on exact firmware-parent names and domain separation, so naming drift would break resolution.
- Study notes: compared with SC9860, this driver uses newer CCF patterns (`CLK_FIXED_FACTOR_HW`, `clk_parent_data`, `_HW`/`_FW_NAME` macros) and cleaner cross-controller parent references. The large AON section is the central nexus: it hosts many root/mux clocks that later gate blocks depend on.
