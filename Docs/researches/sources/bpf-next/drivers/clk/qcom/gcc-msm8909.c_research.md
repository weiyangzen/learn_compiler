# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8909.c

Source group: `group-001136-1ea951cbf8da`
Grouped report: `Docs/researches/groups/group-001136-1ea951cbf8da_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8909.c`
Purpose: GCC driver for MSM8909, positioned between the older MSM8660 style and newer alpha-PLL/QDSP6-era drivers. It covers shared PLLs, BLSP serial blocks, camera, display, GPU, video, SDCC, USB, crypto, interconnect-facing clocks, resets, and several GDSCs.

Important symbols/configuration: DT input clock order is explicitly fixed by the initial enum (`DT_XO`, `DT_SLEEP_CLK`, `DT_DSI0PLL`, `DT_DSI0PLL_BYTE`). Shared roots include `gpll0_early/gpll0`, `gpll1/gpll1_vote`, `gpll2_early/gpll2`, and `bimc_pll_early/bimc_pll`; the split between “early” and postdiv/voted versions reflects shared PLL handling. Most functional clocks are `clk_rcg2` objects with small parent maps such as `gcc_xo_gpll0_map`, `gcc_xo_gpll0_bimc_map`, `gcc_gfx3d_map`, and display/camera-specific DSI maps. Consumer clocks are `clk_branch2_ops` branches. Power domains are represented by `mdss_gdsc`, `oxili_gdsc`, `venus_gdsc`, `venus_core0_gdsc`, and `vfe_gdsc`, with `cxcs` arrays naming associated branch/control registers. The exported integration surfaces are `gcc_msm8909_clocks[]`, `gcc_msm8909_gdscs[]`, and `gcc_msm8909_resets[]`.

Dependencies/integration role: depends on both legacy and newer QCOM clock helpers: `clk-alpha-pll.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `gdsc.h`, and common/reset helpers. It binds only `qcom,gcc-msm8909` and registers through `qcom_cc_probe()`. Compared with MSM8660, this file also models power domains; compared with Milos, it is smaller and lacks extra driver-data features like DFS registration.

Risks: as with the other GCC drivers, correctness is data-driven and tied to register offsets, parent indices, and halt semantics. The DT input enum order is a hard ABI constraint. Some clocks intentionally use `CLK_SET_RATE_PARENT`, `CLK_GET_RATE_NOCACHE`, or floor ops; changing these flags would alter runtime rate negotiation behavior. There is at least one review hotspot where parent counts are easy to mistype in repetitive definitions; for example, `csi0_clk_src` uses `parent_data = gcc_xo_gpll0_data` but `num_parents = ARRAY_SIZE(gcc_xo_gpll0_map)`, which works only if those arrays stay in sync.

Study notes: the file is easiest to understand subsystem-by-subsystem. BLSP shows the standard QUP/I2C/SPI/UART pattern. Camera/display/video/GPU sections illustrate how source clocks, bus clocks, and GDSCs combine for larger blocks. The GDSC `cxcs` arrays are valuable because they show which branch/control registers are considered part of the power domain handshake.
