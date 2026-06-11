# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm7150.c

Source group: `group-001121-7578746c3b04`
Grouped report: `Docs/researches/groups/group-001121-7578746c3b04_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm7150.c`
- Purpose: SM7150 CAMCC driver with a broader external-clock model, several fixed-factor PLL outputs, sleep/XO clocks, multiple camera domains, and one explicit always-on gate enable in probe.
- Important symbols/configuration: DT parents include `DT_BI_TCXO`, `DT_BI_TCXO_AO`, and `DT_CHIP_SLEEP_CLK`; PLL0/1/3/4 are FABIA-based with fixed-factor even/odd outputs, while PLL2 uses AGERA-style main/aux/early outputs; `camcc_sm7150_hws[]` exports non-regmap helper clocks; source clocks cover BPS, CAMNOC, CCI, CPHY, CSI timers, FD, ICP, IFE, IPE, JPEG, LRME, MCLK, sleep, slow-AHB, and XO.
- Dependencies/integration: uses the same Qualcomm clock/GDSC stack plus `qcom,sm7150-camcc.h`; `probe()` configures PLLs, forces `CAMCC_GDSC_CLK` on via `qcom_branch_set_clk_en(regmap, 0xc1a0)`, then registers the controller.
- Risks/quirks visible here: `camcc_pll4` is configured with `camcc_pll3_config`, so PLL3/PLL4 are intentionally or accidentally kept identical from software’s perspective; `camcc_ipe_1_clk` is sourced from `camcc_ipe_0_clk_src` rather than its own RCG; parent naming mixes TCXO, TCXO_AO, and “MX” semantics, so tracing actual hardware roots requires care.
- Study notes: this file shows two common Qualcomm CAMCC techniques together: exporting helper fixed-factor clocks in `clk_hws[]`, and keeping infrastructure clocks alive explicitly before final registration.
