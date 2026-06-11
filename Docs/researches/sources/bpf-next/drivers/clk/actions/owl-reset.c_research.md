# Research: sources/bpf-next/drivers/clk/actions/owl-reset.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-reset.c`
Reset-controller implementation for OWL CMUs. It maps reset IDs through `owl_reset_map`, asserts/deasserts with `regmap_update_bits()`, performs pulse reset with `udelay(1)`, and inverts status semantics because hardware uses `1 = deasserted` while the reset API expects `1 = asserted`. Integration role is per-SoC reset service sharing the same CMU regmap as clocks. Risks/study notes: `owl_reset_reset()` ignores the return codes from assert/deassert.
