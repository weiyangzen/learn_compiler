# Research: sources/bpf-next/drivers/clk/actions/owl-factor.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-factor.h`
Header for factor clocks and tables. It defines `struct clk_factor_table`, `struct owl_factor_hw`, `struct owl_factor`, the `OWL_FACTOR` instantiation macro, and `div_mask()` for width-based field masking. Integration role is the ABI between SoC rate tables and the generic factor helper code. Study note: the table sentinel convention is `.div == 0`.
