# Research: sources/bpf-next/drivers/clk/qcom/a7-pll.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/a7-pll.c`
Purpose: minimal Qualcomm A7 PLL driver for SDX55-class hardware using the Lucid alpha PLL implementation.

Important symbols/configuration:
- Single static PLL instance `a7pll`:
  - offset `0x100`
  - parent `"bi_tcxo"`
  - ops `clk_alpha_pll_lucid_ops`
- Static config `a7pll_config` programs Lucid PLL control registers.
- Probe reads `LUCID_PLL_OFF_L_VAL`; only calls `clk_lucid_pll_configure()` when `l_val == 0`.

Dependencies/integration:
- Uses `clk-alpha-pll.h` helpers and regmap-MMIO.
- Exposed via DT compatible `"qcom,sdx55-a7pll"`.
- Registered as an OF clock provider through `devm_of_clk_add_hw_provider()`.

Risks:
- `a7pll` is a global mutable object; probe-time configuration assumes one compatible instance per system.
- The “configure only if `l_val` is zero” rule assumes boot firmware already programmed valid settings otherwise; bad firmware state will be preserved rather than corrected.

Study notes:
- Compared with `a53-pll.c`, this file is intentionally simple: fixed PLL topology, one compatible, no OPP-derived rate table.
- The existing-register check is the main guard against clobbering firmware-initialized clocks.
