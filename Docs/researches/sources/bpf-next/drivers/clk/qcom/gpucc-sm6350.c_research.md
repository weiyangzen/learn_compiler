# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm6350.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6350.c`
- Purpose: GPUCC driver for `qcom,sm6350-gpucc` with two FABIA PLLs and an exposed fixed-factor CRC divider clock used as the main 3D source parent.
- Important symbols/config: `crc_div` is registered through `clk_hws[]`; PLL0/PLL1 are configured around 506/514 MHz; `gpu_cc_gx_gfx3d_clk_src` uses the CRC-divided path for all listed GPU rates.
- Dependencies: uses both `clk_hws` and `clk_regmap` arrays in `qcom_cc_desc`; probe manually programs GMU wake/sleep bits with local mask macros.
- Integration role: the driver exports a mid-generation Qualcomm GPUCC with ACD subclocks, CX/GX branches, and two GDSCs but no explicit reset table.
- Risks/study notes: the split between parent-map symbolic names (`P_CRC_DIV`, odd/even PLL outputs) and actual parent hardware objects is important for understanding available mux choices.
