# Research: sources/bpf-next/drivers/clk/qcom/apss-ipq-pll.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/apss-ipq-pll.c`
Purpose: shared APSS alpha-PLL driver for multiple IPQ SoCs, selecting one of several PLL implementations/configs from DT match data.

Important symbols/configuration:
- Three reusable PLL templates:
  - `ipq_pll_huayra`
  - `ipq_pll_stromer`
  - `ipq_pll_stromer_plus`
- Per-SoC `alpha_pll_config` blocks:
  - `ipq5018_pll_config`
  - `ipq5332_pll_config`
  - `ipq6018_pll_config`
  - `ipq8074_pll_config`
  - `ipq9574_pll_config`
- `struct apss_pll_data` couples `pll_type`, PLL object, and config.
- Probe:
  - creates regmap
  - pulls match data
  - calls either `clk_alpha_pll_configure()` or `clk_stromer_pll_configure()`
  - registers provider

Dependencies/integration:
- DT-compatible driven:
  - `"qcom,ipq5018-a53pll"`
  - `"qcom,ipq5332-a53pll"`
  - `"qcom,ipq6018-a53pll"`
  - `"qcom,ipq8074-a53pll"`
  - `"qcom,ipq9574-a73pll"`
- Uses `clk-alpha-pll` shared tables/ops for several hardware PLL flavors.

Risks:
- The same static PLL objects are reused across SoC match cases; this assumes only one relevant instance per boot.
- Probe always configures the PLL, unlike `a7-pll.c`; if firmware had already set a required special state, it is overwritten.
- The match table mixes `a53pll` and `a73pll` compatible naming across families, so consumers must rely on DT compatibility rather than clock name semantics.

Study notes:
- This file is a good example of match-data-driven driver reuse: logic stays constant while PLL ops/configs vary by SoC.
- The actual exposed clock name is uniformly `"a53pll"` in the static templates, independent of the compatible string.
