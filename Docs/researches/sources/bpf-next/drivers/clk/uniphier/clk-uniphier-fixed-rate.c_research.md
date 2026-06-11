# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-fixed-rate.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-fixed-rate.c`
Purpose: UniPhier wrapper for fixed-rate clocks. It allocates `struct clk_fixed_rate`, fills in `fixed_rate`, and devm-registers it with no parent. Integration role: available for any UniPhier static clock data entries that model true roots. Dependencies are minimal generic CCF constructs. Study note: this is the simplest UniPhier clock type and serves mainly as input for more complex derived clocks.
