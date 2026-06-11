# Research: sources/bpf-next/drivers/clk/qcom/dispcc-milos.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-milos.c`
- Purpose: DISP_CC driver for the smaller Milos display block; structurally similar to newer Qualcomm drivers but with a much narrower clock tree.
- Important symbols/configuration: one `LUCID_OLE` PLL (`disp_cc_pll0`); parent maps cover one DSI PHY, one DP PHY, GCC display GPLL0, and sleep/XO sources; key RCGs are `mdss_ahb`, `byte0`, `dptx0_{aux,link,pixel0,pixel1}`, `esc0`, `mdp`, `pclk0`, `vsync`, `sleep_clk_src`, and `xo_clk_src`; `disp_cc_milos_clk_regs_configure()` sets `DISP_CC_MISC_CMD` bit `0x10`.
- Dependencies/integration: uses the same Qualcomm clock framework pieces plus `qcom,milos-dispcc.h`; probe is the modern `qcom_cc_probe()` path with `driver_data`, `use_rpm = true`, two GDSCs, and reset mappings for core/core_int2/RSCC.
- Risks: the frequency tables contain non-integer-looking divisors in source form such as `1.5`, so understanding the `F()` macro expansion matters before reasoning about exact hardware programming; there is no local PLL configure call, so initialization behavior relies on the `alpha_plls` path in `qcom_cc_driver_data`.
- Study notes: compared with Kaanapali, this file is a good minimal example of the same framework pattern: one PLL, one DP path, one DSI path, explicit sleep/XO source clocks, and RSCC clocks exposed as first-class branches.
