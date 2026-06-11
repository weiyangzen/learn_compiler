# Research: sources/bpf-next/drivers/clk/qcom/clk-rcg.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-rcg.h`
- Shared type definitions for legacy RCG, dynamic RCG, and modern `clk_rcg2`, plus frequency-table helper macros and DFS registration declarations.
- Important symbols are `freq_tbl`, `freq_multi_tbl`, `mn`, `pre_div`, `src_sel`, `clk_rcg`, `clk_dyn_rcg`, `clk_rcg2`, and `clk_rcg_dfs_data`.
- Study notes: `freq_tbl` and `freq_multi_tbl` back different op families and are stored through a union in `clk_rcg2`; macros like `F()` encode hardware-specific divider representation, not literal divide values.
