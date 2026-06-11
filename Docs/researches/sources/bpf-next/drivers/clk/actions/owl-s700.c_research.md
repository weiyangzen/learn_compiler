# Research: sources/bpf-next/drivers/clk/actions/owl-s700.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-s700.c`
S700 CMU description analogous to S500 but with a different topology: extra mux layers (`cpu`, `noc*`, `hp_clk_mux`), CVBS PLL table, more USB-related no-parent gates, LCD/GPU clocks, and a smaller reset map. Integration role is the S700-specific onecell provider and reset controller driver bound by `"actions,s700-cmu"`. Risks/study notes: same unchecked `owl_clk_regmap_init()` pattern exists; there is explicit FIXME that reset registration should move to common code once all Owl SoCs support it.
