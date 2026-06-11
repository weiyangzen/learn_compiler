# Research: sources/bpf-next/drivers/clk/qcom/clk-branch.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-branch.h`
- Defines the data model for branch gates (`clk_branch`, `clk_mem_branch`) and the common CBCR bitfield helpers used across Qualcomm clock controllers.
- Important symbols are the `BRANCH_*` halt mode constants, CBCR bit macros, and inline helpers like `qcom_branch_set_force_mem_core()` / `qcom_branch_set_clk_en()`.
- Study notes: `halt_check` mixes enum-like values and flag bits in one field; helpers operate directly on `halt_reg`, so SoC drivers must ensure that register really is the CBCR-style block.
