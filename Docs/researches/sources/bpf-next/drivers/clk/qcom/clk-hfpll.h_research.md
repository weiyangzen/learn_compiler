# Research: sources/bpf-next/drivers/clk/qcom/clk-hfpll.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-hfpll.h`
- Declares the per-HFPLL register/range description (`hfpll_data`) and runtime wrapper (`clk_hfpll`) with embedded spinlock.
- Important configuration is the register layout, optional VCO selection mask, default `l_val`, droop/config/user values, and min/max rate bounds.
- Study notes: this header encodes policy in data rather than variant-specific code; callers must supply accurate `low_vco_max_rate`, inversion semantics are not abstracted here, and `init_done` is stateful per instance.
