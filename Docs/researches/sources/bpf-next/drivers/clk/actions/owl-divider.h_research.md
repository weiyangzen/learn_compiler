# Research: sources/bpf-next/drivers/clk/actions/owl-divider.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-divider.h`
Data structures/macros for OWL divider clocks. `struct owl_divider_hw` captures register geometry and optional `clk_div_table`; `struct owl_divider` combines that with `owl_clk_common`; `OWL_DIVIDER_HW` and `OWL_DIVIDER` generate static instances. Integration role is declarative divider description for SoC tables and composite clocks. Study note: the API exposes both recalc and set-rate helpers so other clock types can embed divider semantics without duplicating code.
