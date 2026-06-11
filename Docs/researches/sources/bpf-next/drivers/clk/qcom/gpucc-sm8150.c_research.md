# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8150.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8150.c`
- Purpose: GPUCC driver shared by `qcom,sm8150-gpucc` and `qcom,sc8180x-gpucc`, focused on GMU/CXO/APB/CX/GX support around a single TRION PLL.
- Important symbols/config: `gpu_cc_pll1` is the only PLL; `gpu_cc_gmu_clk_src` swaps between `ftbl_gpu_cc_gmu_clk_src` and `ftbl_gpu_cc_gmu_clk_src_sc8180x` depending on compatible.
- Dependencies: standard Qualcomm CC/GDSC/reset stack plus `of_device_is_compatible()` to patch the GMU frequency table before PLL configuration.
- Integration role: reset IDs include CX, GMU, GX, SPDM, and XO; two GDSCs model the power domains.
- Risks/study notes: the variant-specific frequency-table mutation is global, so probe ordering matters if this code were ever reused in multi-instance contexts.
