# Research: sources/bpf-next/drivers/clk/actions/owl-composite.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-composite.h`
Declarations and construction macros for composite OWL clocks. `union owl_rate` stores the rate-control flavor, `struct owl_composite` combines mux/gate/rate state plus an optional `fix_fact_ops`, and macros like `OWL_COMP_DIV`, `OWL_COMP_FACTOR`, `OWL_COMP_FIXED_FACTOR`, and `OWL_COMP_PASS` build static clock descriptors with `CLK_HW_INIT*`. Integration role is SoC-table ergonomics: the big S500/S700/S900 files instantiate clocks almost entirely through these macros. Study note: these macros always initialize `.regmap = NULL`, relying on `owl_clk_regmap_init()` to patch instances later.
