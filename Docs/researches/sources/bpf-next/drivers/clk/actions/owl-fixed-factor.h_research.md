# Research: sources/bpf-next/drivers/clk/actions/owl-fixed-factor.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-fixed-factor.h`
Minimal wrapper macro for plain fixed-factor clocks. `OWL_FIX_FACT` builds a `struct clk_fixed_factor` with `clk_fixed_factor_ops`, matching how the composite layer embeds fixed-factor behavior. Integration role is convenience for SoC descriptions that need immutable ratios without custom code. Study note: this file only declares, it does not implement any new behavior.
