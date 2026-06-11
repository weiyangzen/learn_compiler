# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm6350.c

Source group: `group-001121-7578746c3b04`
Grouped report: `Docs/researches/groups/group-001121-7578746c3b04_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm6350.c`
- Purpose: SM6350 camera clock controller covering PLL setup, camera functional clocks, branches, exported fixed-factor clock HWs, and multiple camera power domains.
- Important symbols/configuration: FABIA PLL0/1/3 plus AGERA PLL2; `camcc_pll2_out_early` is a standalone `clk_fixed_factor` exported through `camcc_sm6350_hws[]`, while most other outputs are `clk_regmap`; parent maps/data are split across ten variants to model different muxes; GDSCs include `bps`, `ipe_0`, `ife_0/1/2`, and `titan_top`.
- Dependencies/integration: depends on `clk-alpha-pll`, `clk-branch`, `clk-rcg`, Qualcomm common/GDSC helpers, and DT IDs from `qcom,sm6350-camcc.h`; integrates through `camcc_sm6350_desc` and `compatible = "qcom,sm6350-camcc"`.
- Risks/quirks visible here: naming and registration are mixed between `clk_regmap` clocks and raw `clk_hw` exports, so consumers must use the right ID space; many source clocks reuse common frequency tables, especially around IFE/IFE-lite/MCLK; some GDSCs are `VOTABLE` while others are not, which changes power-control semantics across blocks.
- Study notes: this file is useful for understanding how Qualcomm drivers expose non-regmap helper clocks (`clk_hws`) alongside the normal regmap-backed clock table, and how AGERA early/main outputs are modeled differently from FABIA postdivs.
