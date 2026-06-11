# Research: sources/bpf-next/drivers/clk/qcom/gcc-sdx65.c

Source group: `group-001148-10feb17782d2`
Grouped report: `Docs/researches/groups/group-001148-10feb17782d2_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sdx65.c`
- Purpose: Qualcomm Global Clock Controller driver for SDX65. It declares the SoC clock tree, reset lines, and two power domains, then registers them through the common QCOM clock-controller framework.
- Important symbols/configuration: `gpll0` and `gpll0_out_even` are the only PLL roots exposed here. Parent selection is encoded through small `parent_map`/`clk_parent_data` tables, then consumed by `clk_rcg2` sources for BLSP I2C/SPI/UART, GP clocks, SDCC, PDM, PCIe, and USB. Final consumer-facing gates are `clk_branch` instances. `gcc_sdx65_clocks[]`, `gcc_sdx65_resets[]`, `gcc_sdx65_gdscs[]`, `gcc_sdx65_regmap_config`, and `gcc_sdx65_desc` are the registration backbone.
- Dependencies: Uses the Linux common clock framework and Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*`, `common.h`, `gdsc.h`, and `reset.h`; public clock IDs come from `dt-bindings/clock/qcom,gcc-sdx65.h`.
- Integration role: `gcc_sdx65_probe()` maps the regmap with `qcom_cc_map()`, forces several clocks on via `qcom_branch_set_clk_en()` and `regmap_update_bits()` for CPUSS/GNOC-related paths, then hands the descriptor to `qcom_cc_really_probe()`. Device matching is only `"qcom,gcc-sdx65"`.
- Risks: This file is mostly large static data, so correctness depends on register offsets, enum-to-array index alignment, and parent-map slot values being exact. Several branch clocks use `BRANCH_HALT_DELAY` because hardware-controlled GDSCs make halt bits unreliable; that weakens software validation. The many reused frequency tables reduce duplication but make accidental cross-block mismatches harder to spot.
- Study notes: The structure is repetitive and worth reading in layers: PLL roots, parent maps, RCG frequency sources, branch gates, reset/GDSC tables, then the descriptor/probe path. PCIe and USB are good examples of how mux/RCG/divider/branch/GDSC pieces compose into one peripheral clock domain.
