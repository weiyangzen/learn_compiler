# Research: sources/bpf-next/drivers/clk/qcom/lpasscorecc-sc7180.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpasscorecc-sc7180.c`
- Purpose: LPASS core clock-controller and HM GDSC support for SC7180, with separate drivers for the core clock region and HM region.
- Important symbols: `lpass_lpaaudio_dig_pll` is a Fabia PLL with a local `clk_alpha_pll_regs_offset` table; `core_clk_src`, `ext_mclk0_clk_src`, `lpaif_pri_clk_src`, and `lpaif_sec_clk_src` drive key audio data paths; three GDSCs model core/audio/PDC HM domains.
- Dependencies: QCOM CC framework, alpha PLL helpers, runtime PM with PM clocks, and GDSC support.
- Integration role: `lpass_core_cc_sc7180_probe()` powers the device, first registers audio HM GDSCs from region index 1, then maps the core CC region, force-enables a SYSNOC sway clock via raw CBCR address `0x24000`, writes two PLL-related registers before `clk_fabia_pll_configure()`, and finally registers clocks. `lpass_hm_core_probe()` separately registers the HM-core GDSC region from index 0.
- Risks: mutable global regmap config is shared across both drivers; direct register writes around PLL setup are undocumented locally and easy to miss in refactors; the always-on branch enable indicates a hardware dependency not expressed through a modeled clock.
- Study notes: this file is a bridge between the older simple LPASS CC drivers and the more feature-rich SC7280 LPASS audio/core controllers.
