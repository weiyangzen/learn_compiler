# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm6115.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6115.c`
- Purpose: GPUCC driver for `qcom,sm6115-gpucc`, using two default alpha PLLs plus exposed post-dividers (`pll0_out_aux2`, `pll1_out_aux`) to feed the 3D source.
- Important symbols/config: `gpu_cc_pll0` is 1200 MHz-capable and `gpu_cc_pll1` is 640 MHz-capable; `gpu_cc_gx_gfx3d_clk_src` uses AUX/AUX2 outputs for its frequency table up to 980 MHz; probe sets GMU wake/sleep and forces memory/peripheral bits on for `gpu_cc_gx_gfx3d_clk`.
- Dependencies: standard Qualcomm clock helpers plus convenience helpers `qcom_branch_set_wakeup()`, `qcom_branch_set_sleep()`, `qcom_branch_set_force_mem_core()`, and `qcom_branch_set_force_periph_on()`.
- Integration role: clocks, one reset, and two GDSCs are registered through `gpu_cc_sm6115_desc`.
- Risks/study notes: `gpu_cc_parent_data_0[]` and `gpu_cc_parent_data_1[]` use `.index = P_BI_TCXO` instead of the DT index constant, unlike most sibling files; this looks inconsistent and deserves scrutiny if parent lookup issues appear.
