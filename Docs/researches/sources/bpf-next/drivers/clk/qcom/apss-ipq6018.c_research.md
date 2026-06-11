# Research: sources/bpf-next/drivers/clk/qcom/apss-ipq6018.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/apss-ipq6018.c`
Purpose: APSS clock controller for IPQ6018-family hardware, registering an APCS alias clock source/core clock and, on some IPQ53xx variants, adding a notifier that switches parents around CPU rate changes.

Important symbols/configuration:
- Parent options: `xo`, `gpll0`, `pll`, mapped to selector values `0`, `4`, `5`.
- Registered clocks:
  - `apcs_alias0_clk_src` (`clk_rcg2_mux_closest_ops`, offset `0x50`)
  - `apcs_alias0_core_clk` branch at `0x58`, critical
- `cpu_clk_notifier_fn()`:
  - `PRE_RATE_CHANGE` -> switch source parent to `P_GPLL0`
  - `POST_RATE_CHANGE` / `ABORT_RATE_CHANGE` -> restore `P_APSS_PLL_EARLY`
- Probe gates notifier registration on `soc_id` being one of `QCOM_ID_IPQ5332`, `IPQ5322`, `IPQ5300`.

Dependencies/integration:
- Uses Qualcomm SMEM API to read SoC ID.
- Uses `qcom_cc_really_probe()` with parent regmap obtained from the parent device.
- Clock IDs come from `dt-bindings/clock/qcom,apss-ipq.h`.

Risks:
- The notifier is registered on `hw->clk` of the mux source itself, not directly on the PLL; that is intentional here but easy to misunderstand when modifying.
- Variant-specific scaling support is hardcoded by SoC ID; adding new scalable variants requires updating this switch.
- Driver name is `"qcom,apss-ipq6018-clk"` including a comma, which is unusual for a platform driver name and can make diagnostics look like a compatible string.

Study notes:
- This file is similar in intent to the MSM8916/SDX55 APCS drivers, but the safe-parent logic is implemented as a notifier on the exported clock itself.
- `clk_rcg2_mux_closest_ops` indicates parent changes are chosen with rate closeness logic rather than a fixed table-only path.
