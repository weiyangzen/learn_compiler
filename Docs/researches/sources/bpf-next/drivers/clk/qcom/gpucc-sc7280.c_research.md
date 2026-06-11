# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sc7280.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sc7280.c`
- Purpose: GPUCC driver for `qcom,sc7280-gpucc`, extending the SC7180-style layout with two PLLs, HUB clocks/dividers, and extra MND1X clocks.
- Important symbols/config: `gpu_cc_pll1` has a fixed 500 MHz config programmed in probe; `gpu_cc_hub_clk_src` and its two read-only dividers feed AHB/CX-int branches; `gpu_cc_mnd1x_{0,1}_gfx3d_clk` are exposed as standalone branches.
- Dependencies: Qualcomm clock/GDSC/reset helpers plus raw `qcom_branch_set_clk_en()`/`regmap_update_bits()` in probe for always-on setup.
- Integration role: probe configures only PLL1, then forces `GPU_CC_CB_CLK` and `GPUCC_CX_GMU_CLK` on, and sets bit 13 in the GMU CBCR before registration.
- Risks/study notes: the GDSC array variable is named `gpu_cc_sc7180_gdscs[]` even though used by SC7280; harmless but easy to misread during grep-based audits.
