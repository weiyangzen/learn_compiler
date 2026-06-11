# Research: sources/bpf-next/drivers/clk/actions/owl-reset.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-reset.h`
Reset-controller types for OWL SoCs. `struct owl_reset_map` binds reset IDs to register/bit pairs, and `struct owl_reset` packages the reset-controller device, mapping table, and regmap. Integration role is the descriptor format consumed by S500/S700/S900 probe code. Study note: `to_owl_reset()` is the only cast helper needed by the ops file.
