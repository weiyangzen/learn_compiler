# Research: sources/bpf-next/drivers/clk/qcom/videocc-sa8775p.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sa8775p.c`
Purpose: SA8775P/QCS8300 video clock controller with dual PLLs, dual MVS/MVS-C domains, observation clocks, GDSCs, and explicit runtime-PM-managed probe.

Important symbols/configuration: `video_pll0` and `video_pll1` are LUCID_EVO PLLs. `video_cc_mvs0_clk_src` and `video_cc_mvs1_clk_src` feed the two main domains; companion dividers and `*_c_div2_div_clk_src` nodes drive the “c” clocks. `video_cc_sm_div_clk_src` and `video_cc_sm_obs_clk` expose a small observation path. Probe configures both PLLs, optionally rewrites `video_cc_mvs0c_div2_div_clk_src.reg` to a div-3 on QCS8300, and force-enables AHB/SLEEP/XO branches with `qcom_branch_set_clk_en()` before probing.

Dependencies/integration: Relies on runtime PM, `qcom_cc_map()`, direct PLL configuration helpers, GDSCs, reset maps, and compatibility checks between SA8775P and QCS8300.

Risks: Probe writes directly into hardware before the generic registration step, so failures later may leave side effects. The compatibility-specific divider write changes only one path and only on QCS8300; rate mismatches between related clocks are a possible bring-up pitfall. Unlike several sibling video CC drivers, the descriptor here does not carry driver-data metadata for critical CBCRs or PLL lists; probe handles key setup manually.

Study notes: This file is valuable for studying “manual pre-probe conditioning” patterns: runtime PM resume, PLL programming, SoC-specific divider fixups, and explicit always-on branch enables ahead of `qcom_cc_really_probe()`.
