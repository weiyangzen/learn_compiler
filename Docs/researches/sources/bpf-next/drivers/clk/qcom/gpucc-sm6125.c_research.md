# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm6125.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6125.c`
- Purpose: GPUCC driver for `qcom,sm6125-gpucc`, structurally close to SM6115 but exposing PLL objects directly as AUX2 outputs rather than separate postdiv objects.
- Important symbols/config: `gpu_cc_pll0_out_aux2` and `gpu_cc_pll1_out_aux2` are `clk_alpha_pll` instances configured for 1020 MHz and 930 MHz and used directly as parents of `gpu_cc_gx_gfx3d_clk_src`; AHB clock is marked critical.
- Dependencies: common Qualcomm CC/GDSC stack; probe configures both PLLs and applies the same GMU wake/sleep plus force-mem/periph-on helpers as SM6115.
- Integration role: `gpu_cc_sm6125_clocks[]` exports a compact set focused on GX/CX control, without reset maps in the descriptor.
- Risks/study notes: parent data again uses `.index = P_BI_TCXO` rather than DT indices in some arrays; also, unlike SM6115, no reset description is supplied despite active GX/CX domains.
