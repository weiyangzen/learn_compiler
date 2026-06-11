# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm4450.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm4450.c`
- Purpose: Rich GPUCC driver for `qcom,sm4450-gpucc`, with dual PLLs, FF/GMU/GFX3D/HUB/XO routing, many branch clocks, resets, and CX/GX GDSCs.
- Important symbols/config: PLL0/PLL1 are LUCID_EVO at 680 MHz and 500 MHz; `gpu_cc_gx_gfx3d_clk_src` carries the GPU performance table to 1.01 GHz; multiple read-only dividers (`demet`, `hub_ahb`, `hub_cx_int`, `xo`) model hardware-generated ratios.
- Dependencies: depends on common Qualcomm CC helpers plus direct always-on CBCR enable in probe for CB, CXO_AON, and DEMET clocks.
- Integration role: exported arrays include a wide ABI surface for consumers through `dt-bindings/clock/qcom,sm4450-gpucc.h`; resets cover hub, FF, GMU, ACD, GX, and XO sub-blocks.
- Risks/study notes: parent maps list EVEN/ODD variants but parent data points both back to the same PLL `hw`; the selection semantics are encoded in mux values, so rate/debug work must inspect parent maps, not just `.hw` identities.
