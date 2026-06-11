# Research: sources/bpf-next/drivers/clk/qcom/a53-pll.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/a53-pll.c`
Purpose: platform driver for Qualcomm A53 PLL blocks used on MSM8916-era systems, exposing the PLL as a clock provider and optionally deriving supported rates from OPP data.

Important symbols/configuration:
- Fallback table `a53pll_freq[]` contains hardcoded integer-multiplier frequencies from 998.4 MHz to 1.4016 GHz.
- `qcom_a53pll_get_freq_tbl()`:
  - fetches `"xo"` parent clock
  - loads OPP table via `devm_pm_opp_of_add_table()`
  - builds a dynamic `pll_freq_tbl` from OPP frequencies divisible by `xo_freq`
- Probe sets register offsets for classic PLL registers (`l_reg`, `m_reg`, `n_reg`, `config_reg`, `mode_reg`, `status_reg`), uses `clk_pll_sr2_ops`, and registers a provider named `a53pll@...`.

Dependencies/integration:
- Depends on DT-compatible nodes:
  - `"qcom,msm8226-a7pll"`
  - `"qcom,msm8916-a53pll"`
  - `"qcom,msm8939-a53pll"`
- Integrates with OPP if present; otherwise falls back to hardcoded table.
- Uses regmap-MMIO and the `clk_pll`/`clk_regmap` framework helpers.

Risks:
- `qcom_a53pll_get_freq_tbl()` increments `i` on every OPP iteration even when a non-divisible frequency is skipped, so the generated table may contain zeroed holes before the sentinel.
- `dev_pm_opp_put(opp)` is skipped on the `continue` path for non-divisible frequencies, which is a visible reference-leak risk.
- Only integer `l` and `n = 1` entries are generated dynamically; non-integer PLL rates are intentionally excluded.

Study notes:
- This driver is more policy-aware than most PLL drivers because it treats OPP as the source of valid performance points.
- The unique clock name suffixing with `@unit-address` avoids collisions when multiple PLL nodes exist.
