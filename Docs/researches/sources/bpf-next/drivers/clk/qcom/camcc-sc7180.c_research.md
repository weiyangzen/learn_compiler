# Research: sources/bpf-next/drivers/clk/qcom/camcc-sc7180.c

Source group: `group-001119-78e12335f2cc`
Grouped report: `Docs/researches/groups/group-001119-78e12335f2cc_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sc7180.c`
- Purpose: SC7180 camera clock controller with explicit runtime-PM clock acquisition and manual PLL configuration during probe.
- Important symbols/configuration: PLL0/1/3 are Fabia PLLs, PLL2 is Agera; `cam_cc_pll2_out_early` is exported as a standalone fixed-factor `clk_hw`, while `cam_cc_pll2_out_aux` is a postdiv regmap clock. Parent data uses firmware names such as `"bi_tcxo"` instead of DT indices. `cam_cc_sc7180_hws[]` exposes the early PLL output separately from `cam_cc_sc7180_clocks[]`.
- Dependencies: uses `dt-bindings/clock/qcom,camcc-sc7180.h`, Qualcomm clock helpers, runtime PM, and `pm_clock` helpers. Probe requires PM-managed clocks `"xo"` and `"iface"` via `pm_clk_add()`, then configures PLLs with `clk_fabia_pll_configure()` and `clk_agera_pll_configure()`.
- Integration role: `cam_cc_sc7180_probe()` is more operational than the pure data files: it prepares PM clocks, powers the device, maps registers, programs PLLs, and then calls `qcom_cc_really_probe()`. `cam_cc_pm_ops` delegates suspend/resume to `pm_clk_suspend`/`pm_clk_resume`.
- Risks: bring-up hard-fails if `"xo"` or `"iface"` PM clocks are unavailable. The mixed export model (`clk_hws` plus `clks`) means consumers and binding indices must stay aligned. `CLK_OPS_PARENT_ENABLE` on `cam_cc_slow_ahb_clk_src` also makes parent enable semantics part of correctness, not just rate selection.
- Study notes: architecturally this is close to QCS615, but it is older-style and more explicit about PM and PLL programming. The standalone `CAM_CC_PLL2_OUT_EARLY` export is the main ABI detail to watch, because it is not represented as a normal `clk_regmap` entry.
