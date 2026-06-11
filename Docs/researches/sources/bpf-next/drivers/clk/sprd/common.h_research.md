# Research: sources/bpf-next/drivers/clk/sprd/common.h

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/common.h`
- Purpose: common data model for Spreadtrum clock blocks.
- Important symbols/config: `struct sprd_clk_common` embeds `regmap`, register offset, and `clk_hw`; `struct sprd_clk_desc` groups mutable clock objects and exported `clk_hw_onecell_data`; `hw_to_sprd_clk_common()` helper.
- Dependencies: generic `clk-provider`, OF platform helpers, and regmap types.
- Integration role: this header is the base abstraction consumed by gate/div/mux/composite/pll implementations and by SoC descriptor tables.
- Risks: `num_clk_clks` is `unsigned long` while registration loops use `int` elsewhere; no explicit locking field, so synchronization is delegated to regmap/CCF design.
- Study notes: the separation between `clk_clks` and `hw_clks` matters: only the former gets `regmap` backfilled during probe.
