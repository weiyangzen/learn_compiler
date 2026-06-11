# Research: sources/bpf-next/drivers/clk/qcom/clk-regmap-mux-div.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux-div.h`
- Declares the combined mux/div clock structure and the shared `mux_div_set_src_div()` helper.
- Important fields are RCGR-relative geometry (`reg_offset`, source/div widths and shifts), cached `div`/`src`, `parent_map`, and optional `pclk`/notifier state for external coordination.
- Study notes: header comments mention PLL-notifier integration, but this file only defines the storage and helper contract; the policy must be supplied by the embedding driver.
