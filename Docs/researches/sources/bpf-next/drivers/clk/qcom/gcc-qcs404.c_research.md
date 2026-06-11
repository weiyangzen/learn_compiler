# Research: sources/bpf-next/drivers/clk/qcom/gcc-qcs404.c

Source group: `group-001142-4cf99f4d2858`
Grouped report: `Docs/researches/groups/group-001142-4cf99f4d2858_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-qcs404.c`
- Purpose: GCC driver for QCS404, again modeling the SoC clock/reset/power topology for registration with Qualcomm’s common clock framework.
- Important symbols/configuration: base clocks include fixed-factor `cxo`, alpha PLLs (`gpll0_*`, `gpll1_out_main`, `gpll3_out_main`, `gpll4_out_main`), legacy `clk_pll` `gpll6` plus voter-controlled `gpll6_out_aux`, many parent maps keyed by external DT clock inputs (XO, sleep, DSI/HDMI/PCIe PHY outputs), and a large set of `clk_rcg2` generators for BLSP, UART/SPI/I2C, MDSS, USB, SDCC, PCIe, EMAC, GPU, and CDSP. `gcc_qcs404_desc` gathers clocks, resets, clock HWS, and GDSCs.
- Dependencies: same Qualcomm clock framework layers plus `reset-controller.h`. External parent inputs are more prominent here than in the other files: DSI PLL byte/pixel clocks, HDMI PLL clock, PCIe pipe clock, and sleep/XO clocks come from DT indices and named parents.
- Integration role: the exported arrays `gcc_qcs404_hws[]` and `gcc_qcs404_clocks[]` form the ABI surface used by DT binding IDs. `gcc_qcs404_probe()` only programs `gpll3_out_main` via `clk_alpha_pll_configure()` before calling `qcom_cc_really_probe()`. This file also exposes MDSS and Oxili GDSCs and a substantial PCIe/USB reset map, so it is central to display, GPU, storage, and connectivity bring-up.
- Risks: this driver mixes multiple clock object styles (`clk_alpha_pll`, `clk_pll`, `clk_regmap`, `clk_fixed_factor`), so edits must respect the correct ops/voting semantics. Several branch parents depend on external PHY-generated clocks; DT or probe-order issues can break display/PCIe/HDMI clocking. Many critical or voted clocks exist (`CLK_IS_CRITICAL`, `BRANCH_VOTED`, `BRANCH_HALT_VOTED`), so disabling or reparenting them is risky.
- Study notes: QCS404 is a useful reference for older Qualcomm GCC layouts because it shows both modern alpha PLLs and older PLL/voter patterns. The BLSP clock families demonstrate reuse of shared frequency tables across many near-identical instances, while MDSS and PCIe sections show how external PHY clocks are threaded into GCC source selection.
