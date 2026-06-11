# Research: sources/bpf-next/drivers/clk/qcom/clk-rcg2.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-rcg2.c`
- Main backend for CMD_RCGR-style generators: parent switching, M/N/D math, floor/ceil policies, multi-config FM tables, GP synthesis, duty-cycle control, shared safe-source parking, DFS, and display/link-specialized ops.
- Key symbols include `update_config()`, `clk_rcg2_configure()`, `clk_rcg2_calc_mnd()`, the many exported ops tables (`clk_rcg2_ops`, `*_shared_*`, `clk_edp_pixel_ops`, `clk_gfx3d_ops`, `clk_dp_ops`), and DFS helpers `qcom_cc_register_rcg_dfs()` / `clk_rcg2_dfs_populate_freq_table()`.
- Risks/study notes: this is a high-complexity policy hub where the chosen ops must match the table type and hardware behavior; shared-RCG parking relies on cached `parked_cfg`; DFS tables are lazily built and assume parents are registered by the time `determine_rate()` runs; many display/link clocks use fixed approximation tables with tolerance windows.
