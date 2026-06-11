# Research: sources/bpf-next/drivers/clk/qcom/cambistmclkcc-kaanapali.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/cambistmclkcc-kaanapali.c`
Purpose: camera BIST MCLK controller for Kaanapali, providing one PLL plus eight independently selectable MCLK outputs for camera test/bring-up use.

Important symbols/configuration:
- PLL:
  - `cam_bist_mclk_cc_pll0` (Rivian EKO T type) configured to 960 MHz
- Eight nearly identical shared RCGs:
  - `cam_bist_mclk_cc_mclk0_clk_src` through `...mclk7...`
  - parent choices: `bi_tcxo`, PLL even output, PLL main output
  - rate table: 19.2 MHz, 24 MHz, 68.571429 MHz
- Eight corresponding branch clocks `cam_bist_mclk_cc_mclk[0-7]_clk`.
- Descriptor marks a critical CBCR `0x40e0` as `CAM_BIST_MCLK_CC_SLEEP_CLK`.

Dependencies/integration:
- Uses Qualcomm common clock framework with `use_rpm = true`.
- Exposes clock IDs from `dt-bindings/clock/qcom,kaanapali-cambistmclkcc.h`.
- Driver data lists alpha PLLs and critical CBCRs for common setup.

Risks:
- The file includes several headers it does not visibly use (`clk-pll.h`, divider/mux headers, `gdsc.h`, `reset.h`), which suggests codegen/template residue and makes maintenance noisier.
- The “critical CBCR” is named as a sleep clock in the comment, but there is no explicit clock object for it in this file; the descriptor relies on raw register knowledge.
- Extensive repetition across eight MCLK channels means future edits can drift between channels.

Study notes:
- This is a compact subsystem controller: one PLL fan-outs into eight programmable test clocks.
- `hw_clk_ctrl = true` on the RCGs indicates hardware-controlled sharing behavior matters for these outputs.
