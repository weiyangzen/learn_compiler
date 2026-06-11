# Research: sources/bpf-next/drivers/clk/qcom/cambistmclkcc-sm8750.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/cambistmclkcc-sm8750.c`
Purpose: SM8750 variant of the camera BIST MCLK controller, similar to Kaanapali but with a different PLL type/VCO table and an explicit sleep clock source RCG.

Important symbols/configuration:
- PLL:
  - `cam_bist_mclk_cc_pll0` uses Rivian ELU ops/VCOs
  - config still targets 960 MHz
- Eight MCLK source RCGs plus eight branch clocks, same general pattern as Kaanapali.
- Additional `cam_bist_mclk_cc_sleep_clk_src`:
  - parent `DT_SLEEP_CLK`
  - rate table fixed at 32 kHz
- Critical CBCR list uses `0x40f8` for `CAM_BIST_MCLK_CC_SLEEP_CLK`.

Dependencies/integration:
- Uses `qcom_cc_probe()` with `use_rpm = true`.
- Exposes DT clock IDs from `dt-bindings/clock/qcom,sm8750-cambistmclkcc.h`.
- Shared `clk-alpha-pll`, RCG, branch, regmap infrastructure.

Risks:
- Like the Kaanapali variant, the branch corresponding to the sleep clock is not explicitly modeled in the visible code; only the source and raw critical CBCR are present.
- Large amounts of repeated boilerplate across MCLK channels and across SoC variants increase the risk of subtle divergence.
- Parent enum includes `P_SLEEP_CLK`, but only the sleep source RCG uses it; this split modeling is easy to misread.

Study notes:
- Compare this file with the Kaanapali version to see Qualcomm’s common pattern: same clock topology, different PLL implementation and one extra low-speed source.
- The added 12 MHz option in the MCLK frequency table is a visible functional difference versus the Kaanapali variant.
