# Research: sources/bpf-next/drivers/clk/sprd/composite.c

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/composite.c`
- Purpose: clock ops for combined mux+divider clocks.
- Important symbols/config: `sprd_comp_determine_rate`, `sprd_comp_recalc_rate`, `sprd_comp_set_rate`, `sprd_comp_get_parent`, `sprd_comp_set_parent`; exported `sprd_comp_ops`.
- Dependencies: divider helper logic from `div.c` and mux helper logic from `mux.c`, plus generic `divider_determine_rate()`.
- Integration role: backs the many `SPRD_COMP_CLK*` macro instances in SoC files where one register contains both source select and post-divider state.
- Risks: no enable/disable ops, so composites are rate/parent controls only; locking and error propagation are delegated to lower helpers.
- Study notes: rate determination ignores any custom divider table and uses width-only arithmetic, matching the simple internal divider model.
