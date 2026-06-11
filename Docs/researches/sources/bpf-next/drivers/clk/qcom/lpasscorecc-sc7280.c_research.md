# Research: sources/bpf-next/drivers/clk/qcom/lpasscorecc-sc7280.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpasscorecc-sc7280.c`
- Purpose: LPASS core clock-controller and HM GDSC driver for SC7280.
- Important symbols: `lpass_core_cc_dig_pll` is a Lucid PLL with odd and main-divided outputs; `lpass_core_cc_core_clk_src` provides several core operating points up to 204.8 MHz; external IF and MCLK RCGs share a standard audio-rate table; `lpass_core_cc_lpass_core_hm_gdsc` exposes the HM domain.
- Dependencies: QCOM CC framework, Lucid PLL/postdiv helpers, RCG2/divider/branch helpers, and GDSC support.
- Integration role: the main probe maps/registers the core CC block, configures the PLL, and registers clocks; the separate HM probe registers the GDSC-only region by resource index 0. Both are started from `subsys_initcall()`.
- Risks: as in sibling drivers, a mutable global `lpass_core_cc_sc7280_regmap_config` is reused across probes. Only the odd PLL postdiv is exported directly; other rates depend on a read-only divider from the main output, so register definitions must stay aligned with hardware revisions.
- Study notes: compare with `lpasscorecc-sc7180.c` to see the transition from Fabia to Lucid PLLs and from separate audio/core HM handling to a slightly simpler clock set.
